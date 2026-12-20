#!/usr/bin/env bash
# Notify once when battery drops under WARN / CRIT while discharging.
set -u
WARN=20; CRIT=10
state="${XDG_RUNTIME_DIR:-/tmp}/battery-check.level"
bat=$(ls -d /sys/class/power_supply/BAT* 2>/dev/null | head -n1)
cap=${FAKE_CAPACITY:-}; st=${FAKE_STATUS:-}
if [ -z "$cap" ]; then
 [ -n "$bat" ] || exit 0
 cap=$(cat "$bat/capacity" 2>/dev/null); st=$(cat "$bat/status" 2>/dev/null)
fi

case "$cap" in ''|*[!0-9]*) exit 0 ;; esac
if [ "$st" != "Discharging" ]; then rm -f "$state"; exit 0; fi

last=$(cat "$state" 2>/dev/null || echo ok)
if [ "$cap" -le "$CRIT" ] && [ "$last" != crit ]; then
 notify-send -a battery-alert -u critical "Battery critical" "${cap}% left, plug in now"; echo crit > "$state"
elif [ "$cap" -le "$WARN" ] && [ "$cap" -gt "$CRIT" ] && [ "$last" = ok ];

then
 notify-send -a battery-alert -u normal "Battery low" "${cap}% left"; echo warn > "$state"
fi
