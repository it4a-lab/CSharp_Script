# CSharp_Script (a framework created by IT4.)

**Write clean, concise, scripting-style C# without drowning in boilerplate.**

C# is powerful, fast, and strongly typed. But everyday tasks can involve a surprising amount of boilerplate, and eventually,
you'll find yourself typing something like `Console.WriteLine` fifty times a day.

`CSharp_Script` is a framework created by IT4 (@it4a) that provides a lightweight collection of utility methods through one simple static class: `cs`.

Write shorter code for console operations, conversions, mathematics, strings, collections, random generation, date and time, and filesystem operations—while keeping the benefits of C# and the .NET ecosystem, with many more coming soon!

## ✨ Why CSharp_Script?

- **Concise syntax:** Replace commonly used .NET calls with shorter, readable methods.
- **Minimal overhead:** Most methods directly call native .NET APIs, adding little to no work beyond the underlying operation.
- **No third-party dependencies:** Uses built-in .NET APIs without requiring additional third-party packages.
- **Type-safe:** Methods retain C# types, overloads, and compile-time checking.
- **Unicode-aware:** String reversal works with text elements, including many emoji and combining-character sequences.
- **Flexible syntax:** Use `cs.method()` or import the static class globally.

## ⚡ Before VS After

### Standard C#

```csharp
using System;
using System.Globalization;
using System.IO;

Console.Write("Enter multiplier: ");

string? input = Console.ReadLine();

float multiplier = float.Parse(
    input ?? "1",
    CultureInfo.InvariantCulture
);

float value = Math.Clamp(
    Random.Shared.NextSingle() * multiplier,
    0f,
    10f
);

string timestamp = DateTime.Now.ToString(
    "yyyy-MM-dd HH:mm:ss",
    CultureInfo.InvariantCulture
);

Directory.CreateDirectory("output");

File.AppendAllText(
    Path.Combine("output", "log.txt"),
    $"[{timestamp}] Value: {value}{Environment.NewLine}"
);
```

### With CSharp_Script (less boilerplate, quicker to write!)

```csharp
global using static CSharp_Script.cs;

print("Enter multiplier: ");

float multiplier = toFloat(readLine() ?? "1");

float value = clamp(randomFloat() * multiplier, 0f, 10f);

newFolder("output");

appendFile(
    path("output", "log.txt"),
    $"[{dateTime}] Value: {value}{newLine}"
);
```

## 📦 Installation

**Install the package using**:

```bash
dotnet add package CSharp_Script
```

Or using the NuGet Package Manager:

```powershell
Install-Package CSharp_Script
```

## 🚀 Quick Start

**There are two ways to use the library.**

### Option 1: Prefixed style (explicit and avoids naming collisions)

Use `cs.` before each method. Very useful for larger projects, and avoids naming clashes.

```csharp
using CSharp_Script;

cs.log("What is your name?");

string name = cs.readLine() ?? "Traveler";

int roll = cs.randomInt(1, 21);

cs.log($"Welcome, {cs.upper(name)}!");
cs.log($"You rolled a {roll}.");
```

### Option 2: Scripting style (shorter syntax, with possible naming collisions)

Add this global using directive to your project:

```csharp
global using static CSharp_Script.cs;
```

Now you can call methods directly:

```csharp
log("Scanning folder...");

if (folderExists("logs"))
{
    foreach (string file in getFiles("logs"))
    {
        log($"{fileName(file)} ({fileSize(file)} bytes)");
    }
}
```

## 📚 API Reference

All methods and properties are available through the static `cs` class:

```csharp
using static CSharp_Script.cs;
```

### 🖥️ Console

| Method / Property | Description |
|---|---|
| `log(value)` | Prints a value followed by a newline. |
| `print(value)` | Prints a value without a newline. |
| `readLine()` | Reads a line from the console. Returns `null` if input ends. |
| `readKey()` | Reads the next console key press. |
| `warn(value)` | Prints a message with a `[WARNING]` prefix. |
| `error(value)` | Prints a message to standard error with an `[ERROR]` prefix. |
| `textColor` | Gets or sets the console foreground color. |
| `resetColor()` | Resets the console color. |
| `clear()` | Clears the console screen. |
| `beep()` | Plays the default console beep. |
| `title` | Gets or sets the console window title. |
| `cursorLeft` | Gets or sets the cursor's horizontal position. |
| `cursorTop` | Gets or sets the cursor's vertical position. |
| `cursorVisible` | Gets or sets whether the console cursor is visible. |
| `windowWidth` | Gets the console window width. |
| `windowHeight` | Gets the console window height. |
| `cursorPos` | Gets or sets the cursor position as `(left, top)`. |
| `keyAvailable` | Checks whether a console key press is available. |

**### 📝 Trace**

| Method | Description |
|---|---|
| `trace(value)` | Writes a value to trace listeners followed by a newline. |
| `traceWrite(value)` | Writes a value to trace listeners without a newline. |
| `traceInfo(value)` | Writes an informational trace message. |
| `traceWarn(value)` | Writes a warning trace message. |
| `traceError(value)` | Writes an error trace message. |
| `traceFlush()` | Flushes buffered output from trace listeners. |
| `traceClose()` | Flushes and closes trace listeners. |

### 🔄 Conversion

| Method | Description |
|---|---|
| `toInt(value)` | Converts a string to an integer using invariant culture. |
| `toLong(value)` | Converts a string to a long integer using invariant culture. |
| `toFloat(value)` | Converts a string to a float using invariant culture. |
| `toDouble(value)` | Converts a string to a double using invariant culture. |
| `toBool(value)` | Converts a string to a boolean. |
| `toString(value)` | Converts an object to a string using invariant culture. Returns an empty string for `null`. |
| `toByte(value)` | Converts a string to a byte using invariant culture. |
| `toDecimal(value)` | Converts a string to a decimal using invariant culture. |

### 💻 System

| Property / Method | Description |
|---|---|
| `os` | Gets the operating system version string. |
| `machineName` | Gets the computer's name. |
| `userName` | Gets the current user's name. |
| `processorCount` | Gets the number of logical processors. |
| `commandLine` | Gets the full command line used to start the application. |
| `arguments` | Gets the command-line arguments as a string array. |
| `hasArg(arg)` | Checks whether an argument exists, ignoring case. |
| `getArg(arg)` | Gets the argument immediately following the specified argument. Returns `null` if unavailable. |
| `getArgValue(arg)` | Gets a value from an argument in `name=value` format. |
| `is64BitOS` | Checks whether the operating system is 64-bit. |
| `is64BitProcess` | Checks whether the current process is 64-bit. |
| `exit(code = 0)` | Terminates the current process with an exit code. |
| `sleep(milliseconds)` | Blocks the current thread for the specified time. |
| `delay(milliseconds)` | Returns a task that completes after the specified time. |
| `launch(fileName)` | Opens a file or application using the operating system shell. |
| `launch(fileName, arguments)` | Opens a file or application using the shell with arguments. |
| `currentDir` | Gets the current working directory. |
| `newLine` | Gets the platform-specific newline string. |

### 📐 Math

| Method | Description |
|---|---|
| `abs(value)` | Gets the absolute value. Supports `int`, `long`, `float`, `double`, and `decimal`. |
| `sign(value)` | Gets the sign of a number. Supports `int`, `long`, `float`, `double`, and `decimal`. |
| `min(a, b)` | Returns the smaller value. Supports `int`, `long`, `float`, `double`, and `decimal`. |
| `max(a, b)` | Returns the larger value. Supports `int`, `long`, `float`, `double`, and `decimal`. |
| `clamp(value, min, max)` | Restricts a value to the specified range. Supports `int`, `long`, `float`, `double`, and `decimal`. |
| `round(value)` | Rounds a number to the nearest integer value. Supports `float`, `double`, and `decimal`. |
| `round(value, digits)` | Rounds a number to the specified number of decimal places. Supports `float`, `double`, and `decimal`. |
| `sqrt(value)` | Calculates the square root. Supports `float` and `double`. |
| `pow(value, power)` | Raises a number to a specified power. Supports `float` and `double`. Also supports a `double` value with an `int` power. |
| `sin(value)` | Calculates the sine of an angle in radians. Supports `float` and `double`. |
| `cos(value)` | Calculates the cosine of an angle in radians. Supports `float` and `double`. |
| `tan(value)` | Calculates the tangent of an angle in radians. Supports `float` and `double`. |
| `asin(value)` | Calculates the inverse sine. |
| `acos(value)` | Calculates the inverse cosine. |
| `atan(value)` | Calculates the inverse tangent. |
| `atan2(y, x)` | Returns the angle in radians between the positive X-axis and the point `(x, y)`. Supports `float` and `double`. |
| `floor(value)` | Rounds a number down. Supports `float` and `double`. |
| `ceil(value)` | Rounds a number up. Supports `float`, `double` and `decimal`. |
| `truncate(value)` | Removes the fractional part without rounding. Supports `float`, `double`, and `decimal`. |
| `lerp(a, b, t)` | Linearly interpolates between two values. Supports `float`, `double`, and `decimal`. |
| `inverseLerp(a, b, value)` | Calculates the interpolation factor for a value between two endpoints. Supports `float`, `double`, and `decimal`. |
| `map(value, inMin, inMax, outMin, outMax)` | Maps a value from one range to another. Supports `float`, `double`, and `decimal`. |
| `inRange(value, min, max)` | Checks whether a value is inside a range, including its endpoints. Supports `int`, `float`, `double`, and `decimal`. |
| `distance(x1, y1, x2, y2)` | Calculates the distance between two 2D points. Supports `float` and `double`. |
| `hypot(x, y)` | Calculates the hypotenuse from two values. Supports `float` and `double`. |
| `mod(a, b)` | Returns the remainder of a division. Supports `int`, `long`, `float`, `double`, and `decimal`. |
| `exp(value)` | Calculates e raised to the specified power. Supports `float` and `double`. |
| `log(value)` | Calculates the natural logarithm. Supports `float` and `double`. |
| `log(value, baseValue)` | Calculates a logarithm using a custom base. Supports `float` and `double`. |
| `log10(value)` | Calculates the base-10 logarithm. Supports `float` and `double`. |
| `log2(value)` | Calculates the base-2 logarithm. Supports `float` and `double`. |
| `toRad(degrees)` | Converts degrees to radians. |
| `toDeg(radians)` | Converts radians to degrees. |

**Constants**

| Constant | Description |
|---|---|
| `pi` | The value of π. |
| `tau` | The value of 2π. |
| `e` | Euler's number. |
| `degToRad` | Degrees-to-radians conversion factor. |
| `radToDeg` | Radians-to-degrees conversion factor. |

### 🎲 Random

| Method / Property | Description |
|---|---|
| `rng` | Gets the shared `Random` instance. |
| `randomString(length)` | Generates a random alphanumeric string. |
| `randomDouble()` | Generates a random double between 0 and 1. |
| `randomInt(min, max)` | Generates a random integer between `min` (inclusive) and `max` (exclusive). |
| `randomLong(min, max)` | Generates a random 64-bit integer between `min` (inclusive) and `max` (exclusive). |
| `randomFloat()` | Generates a random float between 0 and 1. |
| `randomFloat(min, max)` | Generates a random float within the specified range. |
| `randomDecimal(min, max)` | Generates a random decimal number within the specified range. |
| `randomBool()` | Generates a random boolean. |
| `randomBytes(length)` | Generates an array of random bytes. |
| `randomName(length)` | Generates a pseudorandom alphanumeric name containing only uppercase letters, lowercase letters, and digits. Defaults to 12 characters. Length must be between 3 and 20 characters. |

**### ⏱️ Stopwatch**

| Method / Property | Description |
|---|---|
| `timerStart()` | Starts the shared stopwatch, or resumes it if stopped. |
| `timerResume()` | Resumes the shared stopwatch without resetting elapsed time. |
| `timerStop()` | Stops the stopwatch without resetting elapsed time. |
| `timerReset()` | Resets elapsed time to zero and stops the stopwatch. |
| `timerRestart()` | Resets elapsed time to zero and immediately starts the stopwatch. |
| `timerElapsed` | Gets the elapsed time as a `TimeSpan`. |
| `timerMs` | Gets elapsed time in milliseconds as a `long`. |
| `timerTicks` | Gets elapsed time in stopwatch ticks as a `long`. |
| `timerRunning` | Checks whether the stopwatch is currently running. |

### 🔐 Cryptography

| Method | Description |
|---|---|
| `hash(data)` | Calculates the SHA-256 hash of a byte array. Returns the hash as bytes. |
| `hashString(value)` | Calculates the SHA-256 hash of a UTF-8 string and returns it as a hexadecimal string. |
| `secureBytes(length)` | Generates cryptographically secure random bytes. |
| `secureInt(min, max)` | Generates a cryptographically secure random integer. Minimum is inclusive and maximum is exclusive. |
| `secureLong(min, max)` | Generates a cryptographically secure random 64-bit integer within the specified range. |
| `secureFloat(min, max)` | Generates a cryptographically secure random single-precision floating-point number within the specified range. |
| `secureDouble(min, max)` | Generates a cryptographically secure random double-precision floating-point number within the specified range. |
| `secureDecimal(min, max)` | Generates a cryptographically secure random decimal number within the specified range. |
| `secureBool()` | Generates a cryptographically secure random boolean. |
| `securePassword(length)` | Generates a cryptographically secure random password containing at least one uppercase letter, one lowercase letter, one digit, and one special character. Defaults to 16 characters (minimum 4). |
| `secureString(length)` | Generates a cryptographically secure random string containing uppercase letters, lowercase letters, digits, and special characters. Defaults to 16 characters. |
| `secureName(length)` | Generates a cryptographically secure random alphanumeric name containing only uppercase letters, lowercase letters, and digits. Defaults to 12 characters. Length must be between 3 and 20 characters. |


### 🕒 Date & Time

| Property | Description |
|---|---|
| `now` | Gets the current local date and time. |
| `utcNow` | Gets the current UTC date and time. |
| `today` | Gets the current local date with the time set to midnight. |
| `dateTime` | Gets the current date and time formatted as `yyyy-MM-dd HH:mm:ss`. |
| `date` | Gets the current local date formatted as `yyyy-MM-dd`. |
| `unixTime` | Gets the current Unix timestamp in seconds. |
| `unixTimeMs` | Gets the current Unix timestamp in milliseconds. |
| `unixTimeTicks` | Gets the current UTC time as .NET ticks. |

### 🔤 Strings

| Method | Description |
|---|---|
| `len(value)` | Gets the length of a string in UTF-16 code units. |
| `trimStart(value)` | Removes whitespace from the beginning of a string. |
| `trimEnd(value)` | Removes whitespace from the end of a string. |
| `split(value, separator)` | Splits a string using a character or string separator. |
| `contains(value, search)` | Checks whether a string contains another string, using ordinal comparison. |
| `containsIgnoreCase(value, search)` | Checks whether a string contains another string, ignoring case. |
| `indexOf(value, search)` | Gets the index of the first occurrence of a substring using ordinal comparison. Returns `-1` if not found. |
| `isEmpty(value)` | Checks whether a string is `null` or empty. |
| `isBlank(value)` | Checks whether a string is `null`, empty, or contains only whitespace. |
| `upper(value)` | Converts a string to uppercase using invariant culture. |
| `lower(value)` | Converts a string to lowercase using invariant culture. |
| `trim(value)` | Removes whitespace from both ends of a string. |
| `replace(value, oldValue, newValue)` | Replaces occurrences of a substring. |
| `startsWith(value, search)` | Checks whether a string starts with the specified text. |
| `endsWith(value, search)` | Checks whether a string ends with the specified text. |
| `substring(value, start, length)` | Extracts part of a string. |
| `insert(value, index, text)` | Inserts text at the specified index. |
| `repeat(value, count)` | Repeats a string a specified number of times. |
| `removeWhitespace(value)` | Removes all whitespace characters from a string. |
| `padLeft(value, width, padding = ' ')` | Pads the beginning of a string to the specified width. |
| `padRight(value, width, padding = ' ')` | Pads the end of a string to the specified width. |
| `join(separator, values)` | Joins a collection of values into a string. |
| `concat(values)` | Concatenates multiple objects into a string. |
| `reverse(value)` | Reverses a string by text elements rather than individual UTF-16 characters. |

### 🔎 Regex

| Method | Description |
|---|---|
| `isMatch(value, pattern, options = RegexOptions.None)` | Checks whether a string contains a match for the specified regular expression. |
| `match(value, pattern, options = RegexOptions.None)` | Gets the first match as a `Match` object. |
| `matches(value, pattern, options = RegexOptions.None)` | Gets all matches as a `MatchCollection`. |
| `matchCount(value, pattern, options = RegexOptions.None)` | Gets the number of matches found. |
| `matchGroups(value, pattern, options = RegexOptions.None)` | Gets the captured groups from the first match as a string array, excluding the full match. |
| `replace(value, pattern, replacement, options)` | Replaces regex matches with the specified replacement text. |
| `replaceFirst(value, pattern, replacement, options = RegexOptions.None)` | Replaces only the first regex match. |
| `split(value, pattern, options)` | Splits a string using a regular expression. |
| `escape(value)` | Escapes regex special characters in a string. |
| `unescape(value)` | Removes regex escaping from a string. |

### 📦 Collections

| Method | Description |
|---|---|
| `count(items)` | Gets the number of elements in a collection. |
| `contains(items, value)` | Checks whether a collection contains a value. |
| `indexOf(items, value)` | Gets the index of a value in an `IList<T>`. |
| `shuffle(items)` | Randomly shuffles an `IList<T>` in place. |
| `randomItem(items)` | Gets a random item from an `IReadOnlyList<T>`. |

### 📁 Files & Paths

| Method / Property | Description |
|---|---|
| `copyFolder(source, destination)` | Recursively copies a directory and its contents. |
| `copyFolderContents(source, destination)` | Recursively copies a directory's contents without adding an extra source-directory level. |
| `moveFolder(source, destination)` | Moves a directory to another location. |
| `changeExtension(path, extension)` | Changes a file path's extension. |
| `combinePath(paths)` | Combines multiple path segments. |
| `relativePath(path, relativeTo)` | Gets a relative path from a base path to a target path. |
| `moveFile(source, destination)` | Moves a file to another location. |
| `copyFile(source, destination, overwrite = false)` | Copies a file, optionally overwriting an existing destination. |
| `renameFile(path, newName)` | Renames a file in its current directory. |
| `rootPath(path)` | Gets the root portion of a path. |
| `isPathRooted(path)` | Checks whether a path is rooted. |
| `newFile(path)` | Creates a file. |
| `readFile(path)` | Reads all text from a file. |
| `writeFile(path, content)` | Writes text to a file, replacing existing content. |
| `appendFile(path, content)` | Appends text to a file. |
| `readLines(path)` | Reads all lines from a file into a string array. |
| `writeLines(path, lines)` | Writes a collection of lines to a file. |
| `readBytes(file)` | Reads all bytes from a file. |
| `writeBytes(file, bytes)` | Writes bytes to a file. |
| `fileExists(path)` | Checks whether a file exists. |
| `folderExists(path)` | Checks whether a directory exists. |
| `deleteFile(path)` | Deletes a file. |
| `deleteFolder(path, recursive = false)` | Deletes a directory, optionally including its contents. |
| `getFiles(path)` | Gets the files inside a directory. |
| `getFolders(path)` | Gets the subdirectories inside a directory. |
| `fileSize(path)` | Gets a file's size in bytes. |
| `fullPath(path)` | Converts a path to an absolute path. |
| `tempPath` | Gets the system's temporary directory path. |
| `newFolder(path)` | Creates a directory and returns its `DirectoryInfo`. |
| `path(parts)` | Combines path segments. |
| `dirName(path)` | Gets the directory portion of a path. |
| `fileName(path)` | Gets the file name and extension. |
| `fileNameWithoutExtension(path)` | Gets the file name without its extension. |
| `extension(path)` | Gets the file extension. |

### 🔢 Formatting

| Method | Description |
|---|---|
| `formatNumber(value, format = "N")` | Formats a number using the current culture and a numeric format string. |
| `formatCurrency(value)` | Formats a number as currency using the current culture. |
| `formatDate(value, format = "g")` | Formats a date using the current culture and a date format string. |
| `formatBytes(bytes)` | Converts a byte count into a readable size using B, KB, MB, GB, TB, or PB. |

### ✅ Assertions

| Method | Description |
|---|---|
| `assert(condition, message = "Assertion failed!")` | Throws an `InvalidOperationException` if the condition is false. |
| `assertEqual(expected, actual, message = null)` | Checks whether two values are equal. Throws an `InvalidOperationException` if they differ. |

### 🔍 Validation

| Method | Description |
|---|---|
| `isNumeric(value)` | Checks whether a string can be parsed as a number using the current culture. |
| `isInteger(value)` | Checks whether a string can be parsed as a `long`. |
| `isEmail(value)` | Performs basic email address syntax validation. |
| `isUrl(value)` | Checks whether a string is an absolute HTTP or HTTPS URL. |

### 📄 JSON

| Method | Description |
|---|---|
| `toJson(value)` | Serializes an object into JSON. |
| `fromJson<T>(json)` | Deserializes JSON into the specified type. |
| `writeJson(file, value)` | Serializes an object and writes it to a file. |
| `readJson<T>(file)` | Reads JSON from a file and deserializes it into the specified type. |
| `toJson(value, typeInfo)` | Serializes an object into JSON using source-generated metadata (Native AOT). |
| `fromJson<T>(json, typeInfo)` | Deserializes JSON using source-generated metadata (Native AOT). |
| `writeJson(file, value, typeInfo)` | Serializes an object and writes it to a file using source-generated metadata (Native AOT). |
| `readJson<T>(file, typeInfo)` | Reads JSON from a file and deserializes it into the specified type using source-generated metadata (Native AOT). |

### 🌐 HTTP / HTTPS

| Method / Property | Description |
|---|---|
| `get(url)` | Sends an HTTP GET request and returns the response body as a string. |
| `get(url, cancellationToken)` | Sends an HTTP GET request with cancellation support. |
| `post(url, content)` | Sends an HTTP POST request with JSON content and returns the response body. |
| `put(url, content)` | Sends an HTTP PUT request with JSON content and returns the response body. |
| `patch(url, content)` | Sends an HTTP PATCH request with JSON content and returns the response body. |
| `delete(url)` | Sends an HTTP DELETE request and returns the response body. |
| `head(url)` | Sends an HTTP HEAD request and checks whether the response indicates success. |
| `send(method, url, content = null, contentType = "application/json")` | Sends a custom HTTP request using the specified method, URL, and optional content. |
| `download(url)` | Downloads a URL and returns its response body as a string. |
| `downloadBytes(url)` | Downloads a URL and returns its contents as a byte array. |
| `downloadFile(url, destination)` | Downloads a URL and saves its contents to a file. |
| `status(url)` | Gets the HTTP status code returned by a URL. |
| `headers(url)` | Gets the response headers as a string array. |
| `isOnline(url)` | Checks whether a URL responds with a successful HTTP status code. |
| `isHttp(url)` | Checks whether a URL uses the HTTP scheme. |
| `isHttps(url)` | Checks whether a URL uses the HTTPS scheme. |
| `host(url)` | Gets the hostname from an absolute URL. Returns `null` if invalid. |
| `timeout` | Gets or sets the shared HTTP client's request timeout. |
| `userAgent` | Gets or sets the shared HTTP client's User-Agent header. |
| `baseAddress` | Gets or sets the shared HTTP client's base address. |

### 🌐 Environment Variables

| Method | Description |
|---|---|
| `getEnv(name)` | Gets the value of an environment variable. |
| `setEnv(name, value, target = Process)` | Sets an environment variable for the specified target. |
| `hasEnv(name)` | Checks whether an environment variable exists. |

### 📂 Application Directories

| Property | Description |
|---|---|
| `appDir` | Gets the application's base directory. |
| `appDataDir` | Gets the user's roaming application data directory. |
| `localAppDataDir` | Gets the user's local application data directory. |
| `documentsDir` | Gets the user's Documents directory. |
| `desktopDir` | Gets the user's Desktop directory. |
| `userProfileDir` | Gets the current user's profile directory. |

### 🔐 Base64 & Encoding

| Method | Description |
|---|---|
| `toBase64(value)` | Encodes a UTF-8 string into Base64. |
| `fromBase64(value)` | Decodes a Base64 string into UTF-8 text. |
| `toBytes(value)` | Converts a string into a UTF-8 byte array. |
| `fromBytes(bytes)` | Converts a UTF-8 byte array into a string. |

### 🖥️ Platform Helpers

| Property | Description |
|---|---|
| `isWindows` | Checks whether the application is running on Windows. |
| `isLinux` | Checks whether the application is running on Linux. |
| `isMacOS` | Checks whether the application is running on macOS. |
| `is64Bit` | Checks whether the operating system is 64-bit. |

### 🆔 GUID Helpers

| Method | Description |
|---|---|
| `guid()` | Generates a new GUID in the standard format. |
| `guidN()` | Generates a new GUID in compact format without hyphens. |

### 🌍 Culture & Localization

| Method / Property | Description |
|---|---|
| `culture` | Gets or sets the current culture and UI culture. |
| `setCulture(name)` | Sets the current culture and UI culture using a culture name. |
| `formatLocal(value)` | Converts a number to a string using the current culture. |
| `parseLocal(value)` | Parses a number using the current culture. |

### ⚙️ Process Helpers

| Method | Description |
|---|---|
| `run(file)` | Starts a file or application using the operating system shell. |
| `runWait(file, arguments = "")` | Starts a process without shell execution, waits for it to exit, and returns its exit code. |

### 💾 Binary Files

| Method | Description |
|---|---|
| `readBytes(file)` | Reads a file into a byte array. |
| `writeBytes(file, bytes)` | Writes a byte array to a file. |

---

## 📝 Notes & Behavior

- **C# is still C#.** CSharp_Script provides convenient helper methods, but it does not remove C#'s type system, language features, or access to the .NET ecosystem.
- **Static usage:** You can import the helper class with `using static CSharp_Script.cs;` to call methods without writing `cs.` every time.
- **Culture:** Conversion helpers such as `toInt`, `toFloat`, and `toDouble` use invariant culture. Formatting helpers such as `formatNumber`, `formatCurrency`, and `formatDate` use the current culture.
- **Local formatting:** `formatLocal` and `parseLocal` use `CultureInfo.CurrentCulture`. You can change the current culture with `culture` or `setCulture`.
- **Math ranges:** `clamp` throws an exception if the minimum is greater than the maximum. `inRange` does the same. `map` and `inverseLerp` throw an `ArgumentException` when their input endpoints are equal.
- **Interpolation:** `lerp` does not restrict `t` to the range 0–1, so it can also extrapolate beyond the endpoints.
- **Random integers:** `randomInt(min, max)` includes the minimum and excludes the maximum. The minimum and maximum can be equal, but the minimum cannot be greater than the maximum.
- **Random floats:** `randomFloat(min, max)` uses a randomly generated value in the range [0, 1) to calculate the result. The maximum is normally exclusive. The method does not validate that `min` is less than or equal to `max`.
- **Random strings:** `randomString` uses `Random.Shared`, so it is suitable for ordinary random strings and identifiers, but not security-sensitive tokens or passwords.
- **Shared RNG:** `rng` returns `Random.Shared`, meaning calls through it share the same random generator used by the other random helpers.
- **String comparison:** `contains`, `startsWith`, and `endsWith` use ordinal, case-sensitive comparisons. `containsIgnoreCase` uses ordinal, case-insensitive comparison.
- **String reversal:** `reverse` reverses text elements, which better preserves characters made up of multiple Unicode code points than reversing individual UTF-16 characters.
- **Collections:** `shuffle` modifies the supplied list directly. `randomItem` throws an `ArgumentException` if the list is empty.
- **File creation:** `newFile` uses `File.Create`, which creates a new file or truncates an existing file to zero length.
- **Folder copying:** `copyFolder` copies files and subdirectories recursively, overwrites files with matching names, and creates destination directories as needed. It rejects a destination that is the source directory or is inside the source directory.
- **File operations:** File and directory methods use the underlying .NET APIs. Invalid paths, missing directories, permissions, and other I/O problems can cause standard .NET exceptions.
- **File size:** `fileSize` throws a `FileNotFoundException` if the specified file does not exist.
- **Path helpers:** `path` and `combinePath` both combine path segments using the platform's path rules.
- **Command-line arguments:** `arguments` includes the executable path as its first entry. `getArg` returns the item after the matching argument, while `getArgValue` looks for arguments in `name=value` format.
- **Process execution:** `run` uses shell execution, making it suitable for opening files, URLs, and applications through the operating system. `runWait` does not use shell execution, waits for the process to finish, and returns its exit code.
- **JSON:** JSON serialization and deserialization use `System.Text.Json`. The result of `fromJson<T>` and `readJson<T>` can be `null`, depending on the JSON and target type.
- **Email validation:** `isEmail` performs basic syntax validation only. It does not verify that an address exists or can receive email.
- **URL validation:** `isUrl` accepts absolute HTTP and HTTPS URIs. It does not check whether the URL is reachable.
- **Environment variables:** `hasEnv` returns `true` when the variable exists, even if its value is an empty string.
- **Base64:** Base64 helpers encode and decode UTF-8 text. They are not intended to encrypt or protect sensitive data.
- **Platform detection:** `is64Bit` and `is64BitOS` both report operating-system bitness. `is64BitProcess` reports the bitness of the running process.
- **GUIDs:** `guid()` returns the standard hyphenated representation. `guidN()` returns the same kind of GUID without hyphens.
- **Exceptions:** These helpers generally preserve the exceptions thrown by the underlying .NET methods. They are convenience wrappers, not exception-handling replacements.
- **Stopwatch:** All `timer...` helpers use one shared stopwatch instance. They do not create independent timers. Use `timerRestart()` to begin a fresh measurement, `timerStop()` to pause it, and `timerResume()` or `timerStart()` to continue it.
- **Stopwatch precision:** `timerElapsed` returns a `TimeSpan`. `timerMs` returns whole milliseconds, while `timerTicks` returns stopwatch ticks. Stopwatch ticks are not necessarily equivalent to `TimeSpan` ticks.
- **Trace output:** Trace methods write through .NET trace listeners, not directly to the console. Output depends on the configured listeners and application environment.
- **Trace lifecycle:** `traceFlush()` flushes buffered output. `traceClose()` closes trace listeners, so it should generally be called when tracing is finished.
- **Trace configuration:** Trace output can depend on build configuration, compilation symbols, and listener configuration.

- **Regex:** Regex helpers use .NET's `System.Text.RegularExpressions` APIs. Patterns follow standard NET regular expression syntax. `RegexOptions` can be used to configure matching behavior.
- **Regex overloads:** `replace` and `split` support regex overloads that require a `RegexOptions` argument, keeping them distinguishable from the regular string-based overloads.
- **Regex replacement:** `replaceFirst` replaces only the first match. The other regex replacement method replaces all matches.
- **HTTP client:** HTTP helpers share one static `HttpClient` instance to allow connection reuse and avoid repeatedly creating clients.
- **HTTP responses:** Methods that return response content throw an exception for unsuccessful HTTP status codes. `status` returns the status code without requiring a successful response.
- **HTTP availability:** `isOnline` performs an HTTP GET request and checks for a successful status code. It does not guarantee general internet connectivity.
- **HTTP configuration:** Configure `timeout`, `userAgent`, and `baseAddress` before sending requests. Some `HttpClient` settings cannot be changed after requests have started.
- **HTTP content:** `post`, `put`, and `patch` send JSON content by default. Use `send` to specify a different content type or HTTP method.
- **HTTP downloads:** `downloadFile` downloads the response into memory before writing it to disk.
- **HTTP cancellation:** The GET overload accepts a `CancellationToken`. Other HTTP methods do not currently expose cancellation-token overloads.
- **HTTP errors:** Network failures, timeouts, invalid URLs, and unsuccessful responses can throw standard .NET exceptions.

## 📄 License

**CSharp_Script Attribution License (Custom License)**

CSharp_Script is licensed under the custom CSharp_Script Attribution License.

You are free to:

- Use the library in personal, open-source, and commercial projects.
- Modify and adapt the source code.
- Redistribute original or modified versions.
- Sell copies or incorporate the library into commercial software.

**Attribution is required.** You must clearly credit:

**IT4 (@it4a) — Original Creator of CSharp_Script**

Attribution must be visible to end users, such as in your project's README, credits screen, About page, or documentation.

This requirement also applies to modified and redistributed versions.

See the [`LICENSE`](LICENSE) file for the complete license terms.

## find IT4 online hehe

-- YouTube: https://www.youtube.com/@it4a

---

**CSharp_Script — Less boilerplate. Build faster.**
