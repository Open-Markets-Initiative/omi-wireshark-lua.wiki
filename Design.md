## Overview

The Lua Wireshark Dissector Generator produces a **single, self-contained Lua file** for each binary protocol specification. The generated dissector is designed to be **safe** (pure Lua, no compiled dependencies), **portable** (works on any platform with Wireshark), and **editable** (human-readable 