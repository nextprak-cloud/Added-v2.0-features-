# Added-v2.0-features-
import argparse
import json
import os
import shutil
import time
from datetime import datetime

CONFIG_FILE = "config.json"

DEFAULT_CONFIG = {
    "input_dir": "notes_input",
    "priority_dir": "priority_notes",
    "processed_dir": "processed_notes",
    "state_file": "processed_state.json",
    "log_file": "automation.log",
    "summary_file": "summary_report.txt",
    "extensions": [".txt", ".md", ".log"],
    "interval_seconds": 10,
    "move_processed": False,
    "keywords": ["urgent", "important", "todo", "deadline"],
}


def load_or_create_config():
  if not os.path.exists(CONFIG_FILE):
    with open(CONFIG_FILE, "w", encoding="utf-8") as f:
      json.dump(DEFAULT_CONFIG, f, indent=2)
    return DEFAULT_CONFIG.copy()

  try:
    with open(CONFIG_FILE, "r", encoding="utf-8") as f:
      user_cfg = json.load(f)
  except (json.JSONDecodeError, OSError):
    return DEFAULT_CONFIG.copy()

  merged = DEFAULT_CONFIG.copy()
  if isinstance(user_cfg, dict):
    merged.update(user_cfg)
  return merged


def log_message(log_file, level, msg):
  stamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
  line = f"[{stamp}] [{level}] {msg}"
  print(line)
  try:
    with open(log_file, "a", encoding="utf-8") as f:
      f.write(line + "\n")
  except OSError:
    pass


def load_state(state_file):
  if os.path.exists(state_file):
    try:
      with open(state_file, "r", encoding="utf-8") as f:
        data = json.load(f)
        return data if isinstance(data, dict) else {}
    except (json.JSONDecodeError, OSError):
      return {}
  return {}


def save_state(state_file, state):
  try:
    with open(state_file, "w", encoding="utf-8") as f:
      json.dump(state, f, indent=2)
  except OSError:
    pass


def extract_quick_preview(content, max_lines=3):
  non_empty = [line.strip() for line in content.splitlines() if line.strip()]
  if not non_empty:
    return "Empty file"
  preview = " | ".join(non_empty[:max_lines])
  return preview[:140] + ("..." if len(preview) > 140 else "")


def write_summary_report(cfg, state):
  summary_path = cfg.get("summary_file", "summary_report.txt")
  total_files = len(state)
  priority_count = sum(
      1
      for info in state.values()
      if isinstance(info, dict) and info.get("priority")
  )

  lines = []
  lines.append("=" * 50)
  lines.append(
      "SMART FILE AUTOMATOR v2.0 - SUMMARY REPORT"
  )
  lines.append(f"Updated At : {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
  lines.append(f"Total Tracked : {total_files}")
  lines.append(f"Priority Files: {priority_count}")
  lines.append("=" * 50)

  for fname, info in sorted(state.items()):
    if not isinstance(info, dict):
      continue
    tag = "PRIORITY" if info.get("priority") else "NORMAL"
    kw_text = (
        ", ".join(info.get("matched_keywords", []))
        if info.get("matched_keywords")
        else "None"
    )
    lines.append(
        f"- {fname} [{tag}] | Lines: {info.get('lines', 0)} | Words:"
        f" {info.get('words', 0)} | Keywords: {kw_text}"
    )
    lines.append(f"  Preview: {info.get('preview', '')}")

  try:
    with open(summary_path, "w", encoding="utf-8") as f:
      f.write("\n".join(lines) + "\n")
  except OSError as e:
    log_message(
        cfg["log_file"], "ERROR", f"Summary report likhi nahi ja saki: {e}"
    )


def process_single_file(filename, cfg, state):
  input_dir = cfg["input_dir"]
  src_path = os.path.join(input_dir, filename)

  try:
    st = os.stat(src_path)
  except OSError as e:
    log_message(
        cfg["log_file"], "ERROR", f"Stat nahi ho paya '{filename}': {e}"
    )
    return False

  signature = f"{st.st_size}_{int(st.st_mtime)}"
  existing = state.get(filename)
  if isinstance(existing, dict) and existing.get("signature") == signature:
    return False

  try:
    with open(src_path, "r", encoding="utf-8", errors="replace") as f:
      content = f.read()
  except OSError as e:
    log_message(
        cfg["log_file"], "ERROR", f"File padhi nahi ja saki '{filename}': {e}"
    )
    return False

  lines_count = len(content.splitlines())
  words_count = len(content.split())
  lower_text = content.lower()
  keywords = [str(k).lower() for k in cfg.get("keywords", [])]
  matched = [k for k in keywords if k in lower_text]
  is_priority = len(matched) > 0
  preview = extract_quick_preview(content)

  try:
    if is_priority:
      os.makedirs(cfg["priority_dir"], exist_ok=True)
      shutil.copy2(src_path, os.path.join(cfg["priority_dir"], filename))
      log_message(
          cfg["log_file"],
          "PRIORITY",
          f"'{filename}' -> match: {', '.join(matched)} (Lines:"
          f" {lines_count}, Words: {words_count})",
      )
    else:
      log_message(
          cfg["log_file"],
          "INFO",
          f"'{filename}' processed (Lines: {lines_count}, Words:"
          f" {words_count})",
      )

    if cfg.get("move_processed"):
      os.makedirs(cfg["processed_dir"], exist_ok=True)
      shutil.move(src_path, os.path.join(cfg["processed_dir"], filename))

    state[filename] = {
        "signature": signature,
        "priority": is_priority,
        "matched_keywords": matched,
        "lines": lines_count,
        "words": words_count,
        "preview": preview,
    }
    save_state(cfg["state_file"], state)
    return True

  except OSError as e:
    log_message(
        cfg["log_file"],
        "ERROR",
        f"Action fail hua '{filename}' par: {e}",
    )
    return False


def has_allowed_extension(filename, extensions):
  lower_name = filename.lower()
  exts = tuple(ext.lower() for ext in extensions if isinstance(ext, str))
  return lower_name.endswith(exts) if exts else False


def scan_once(cfg, state):
  input_dir = cfg["input_dir"]
  os.makedirs(input_dir, exist_ok=True)

  try:
    entries = sorted(os.listdir(input_dir))
  except OSError as e:
    log_message(
        cfg["log_file"], "ERROR", f"Folder read nahi ho paya '{input_dir}': {e}"
    )
    return

  updated_any = False
  extensions = cfg.get("extensions", [".txt"])

  for name in entries:
    if has_allowed_extension(name, extensions):
      full = os.path.join(input_dir, name)
      if os.path.isfile(full):
        if process_single_file(name, cfg, state):
          updated_any = True

  if updated_any:
    write_summary_report(cfg, state)


def main():
  parser = argparse.ArgumentParser(description="Smart File Automator v2.0")
  parser.add_argument(
      "--once",
      action="store_true",
      help="Sirf ek baar scan karke band ho jaye",
  )
  parser.add_argument(
      "--interval",
      type=int,
      help="Loop me kitne second baad scan kare (config ko override karega)",
  )
  args = parser.parse_args()

  cfg = load_or_create_config()
  interval = args.interval if args.interval else cfg.get("interval_seconds", 10)
  state = load_state(cfg["state_file"])

  log_message(
      cfg["log_file"],
      "START",
      f"v2.0 watching '{cfg['input_dir']}' (interval={interval}s,"
      f" once={args.once})",
  )

  if args.once:
    scan_once(cfg, state)
    write_summary_report(cfg, state)
    log_message(cfg["log_file"], "DONE", "Ek baar ka scan poora hua.")
    return

  try:
    while True:
      scan_once(cfg, state)
      time.sleep(max(1, interval))
  except KeyboardInterrupt:
    write_summary_report(cfg, state)
    log_message(cfg["log_file"], "STOP", "User dwara tool band kiya gaya.")


if __name__ == "__main__":
  main()
  
