## **What `findrs` Is About**

`findrs` (a portmanteau of "find" + "rs" for Rust) is a **file searching utility** that specifically looks for:
1. **Files** with certain extensions (`.rs` files for Rust code)
2. **Content** within those files (searching for specific text patterns like `"fn main"`)
3. **Saves results** to a file for later review

**Real-world analogy:** It's like a simplified combination of `grep` (search content) + `find` (search files) but focused and easier to use.

---

## **Flag-by-Flag Explanation**

### `--path ./`
**What it means:** The directory path to start searching from
- `./` means "current directory"
- Could be `/home/user/projects` or `../sibling-folder`
- The tool will search **recursively** (including all subfolders)

**Example alternatives:**
- `--path ~/Documents` - Search your Documents folder
- `--path /var/log` - Search system logs
- `--path .` - Same as `./` (current directory)

### `--ext rs`
**What it means:** File extension filter
- Only search files ending in `.rs` (Rust source files)
- The dot is optional - `rs` or `.rs` both work
- **Important:** Filters *before* searching content, saving time

**Example alternatives:**
- `--ext txt` - Search text files
- `--ext py` - Search Python files
- `--ext "md,txt"` - Search multiple extensions (advanced feature)

### `--keyword "fn main"`
**What it means:** Text pattern to search for within files
- Looks for the literal string `"fn main"`
- Would find lines like `fn main() {` or `pub fn main() -> Result<()> {`
- **Case-sensitive** unless you add a `--ignore-case` flag

**Example alternatives:**
- `--keyword "TODO:"` - Find all TODO comments
- `--keyword "struct"` - Find struct definitions
- `--keyword "unwrap()"` - Find potentially dangerous unwraps
- `--keyword "println!"` - Find debug prints

### `--output results.txt`
**What it means:** Where to save the search results
- Creates (or overwrites) `results.txt` in current directory
- Contains list of matches with file paths and line numbers
- If omitted, could just print to console

**Example output in `results.txt`:**
```
./src/main.rs:3:fn main() {
./examples/demo.rs:5:fn main() {
./test/test_app.rs:10:async fn main() -> Result<()> {
```

---

## **What Happens Under the Hood**

When you run:
```bash
findrs --path ./ --ext rs --keyword "fn main" --output results.txt
```

The program does this:

1. **Walks directory tree** starting at `./`
2. **Filters files** to only `.rs` extension
3. **Opens each .rs file** and reads it line by line
4. **Searches each line** for `"fn main"`
5. **Writes matches** to `results.txt` with format: `file:line:matched_text`
