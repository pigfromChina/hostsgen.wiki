```ruby
CFG_FILENAME = ENV["HOSTSGEN_CFG"] || "hostsgen.yml"
MOD_FILENAME = ENV["HOSTSGEN_MOD"] || "mod.txt"
HEAD_FILENAME = ENV['HOSTSGEN_HEAD'] || "head.txt"
OUTPUT_EVAL = ENV['HOSTSGEN_EVAL'] || "@loc + ' ' + @host"

# valid hostname may contain ASCII char A-Z, a-z, 0-9 and '.', '-'.
HOSTNAME_VALID_CHARS = ENV['HOSTSGEN_VALID_CHARS'] || "AaBbCcDdEeFfGgHhIiJjKkLlMmNnOoPpQqRrSsTtUuVvWwXxYyZz1234567890-."
```
name|description
:--|:--
HOSTSGEN_CFG|overrides origin config file name (hostsgen.yml)
MOD_FILENAME|overrides origin module config name(mod.txt)
HEAD_FILENAME|overrides origin head text file name(head.txt)
OUTPUT_EVAL|use custom log format like "add addr=" + @loc + " host=" + @host