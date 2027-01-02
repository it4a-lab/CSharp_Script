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

### 📝 Trace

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

### Conversion with fallback

Convert strings to numeric or boolean values, returning a fallback when conversion fails. String conversion returns the fallback only when the input is `null`.

| Method | Description |
|---|---|
| `toInt(value, fallback)` | Converts a string to an integer using invariant culture, or returns the fallback. |
| `toLong(value, fallback)` | Converts a string to a long integer using invariant culture, or returns the fallback. |
| `toFloat(value, fallback)` | Converts a string to a float using invariant culture, or returns the fallback. |
| `toDouble(value, fallback)` | Converts a string to a double using invariant culture, or returns the fallback. |
| `toBool(value, fallback)` | Converts a string to a boolean, or returns the fallback. |
| `toString(value, fallback)` | Converts an object to a string using invariant culture, or returns the fallback for null. |
| `toByte(value, fallback)` | Converts a string to a byte using invariant culture, or returns the fallback. |
| `toDecimal(value, fallback)` | Converts a string to a decimal using invariant culture, or returns the fallback. |F

### Try conversion

Attempts to convert a value without throwing an exception. Returns `true` if conversion succeeds, otherwise returns `false` and assigns the default value to the output parameter.

| Method | Description |
|---|---|
| `tryInt(value, out result)` | Attempts to convert a string to an integer using invariant culture. |
| `tryLong(value, out result)` | Attempts to convert a string to a long integer using invariant culture. |
| `tryFloat(value, out result)` | Attempts to convert a string to a float using invariant culture. |
| `tryDouble(value, out result)` | Attempts to convert a string to a double using invariant culture. |
| `tryBool(value, out result)` | Attempts to convert a string to a boolean. |
| `tryString(value, out result)` | Attempts to convert an object to a string using invariant culture. |
| `tryByte(value, out result)` | Attempts to convert a string to a byte using invariant culture. |
| `tryDecimal(value, out result)` | Attempts to convert a string to a decimal using invariant culture. |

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

### ⏱️ Stopwatch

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
| `year` | Gets the current local year. |
| `month` | Gets the current local month (1–12). |
| `day` | Gets the current local day of the month. |
| `hour` | Gets the current local hour (0–23). |
| `minute` | Gets the current local minute. |
| `second` | Gets the current local second. |
| `now` | Gets the current local date and time. |
| `utcNow` | Gets the current UTC date and time. |
| `today` | Gets the current local date with the time set to midnight. |
| `dateTime` | Gets the current date and time formatted as `yyyy-MM-dd HH:mm:ss`. |
| `date` | Gets the current local date formatted as `yyyy-MM-dd`. |
| `unixTime` | Gets the current Unix timestamp in seconds. |
| `unixTimeMs` | Gets the current Unix timestamp in milliseconds. |
| `unixTimeTicks` | Gets the current UTC time as .NET ticks. |

### 📅 Date & Time — Additional Methods

| Method | Description |
|---|---|
| `addDays(value, days)` | Adds a specified number of days to a date. |
| `addHours(value, hours)` | Adds hours to a date. |
| `addMinutes(value, minutes)` | Adds minutes to a date. |
| `addSeconds(value, seconds)` | Adds seconds to a date. |
| `addMonths(value, months)` | Adds months to a date. |
| `addYears(value, years)` | Adds years to a date. |
| `difference(start, end)` | Gets the difference between two dates as a `TimeSpan`. |
| `diffDays(start, end)` | Gets the difference in total days. |
| `diffHours(start, end)` | Gets the difference in total hours. |
| `diffMinutes(start, end)` | Gets the difference in total minutes. |
| `diffSeconds(start, end)` | Gets the difference in total seconds. |
| `isToday(value)` | Checks whether a date represents today. |
| `isWeekend(value)` | Checks whether a date falls on Saturday or Sunday. |
| `isWeekday(value)` | Checks whether a date falls on a weekday. |
| `startOfDay(value)` | Gets the beginning of the specified day. |
| `endOfDay(value)` | Gets the last tick of the specified day. |
| `startOfMonth(value)` | Gets the first day of the specified month. |
| `endOfMonth(value)` | Gets the last tick of the specified month. |
| `daysInMonth(year, month)` | Gets the number of days in a specified month. |
| `parseDate(value)` | Parses a date string using the current culture. |
| `formatTime(value, format = "HH:mm:ss")` | Formats a date using the current culture and specified format. |
| `fromUnixTime(timestamp)` | Converts a Unix timestamp in seconds to local date and time. |
| `fromUnixTimeMs(timestamp)` | Converts a Unix timestamp in milliseconds to local date and time. |
| `toUnixTime(value)` | Converts a date to a Unix timestamp in seconds. |
| `toUnixTimeMs(value)` | Converts a date to a Unix timestamp in milliseconds. |
| `tryParseDate(value, out result)` | Attempts to parse a date string using the current culture. Returns `false` if parsing fails. |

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

### 🔤 String Extensions

| Method | Description |
|---|---|
| `capitalize(value)` | Capitalizes the first character of a string. |
| `titleCase(value)` | Converts a string to title case using the current culture. |
| `wordCount(value)` | Counts the number of whitespace-separated words. |
| `truncate(value, maxLength, suffix = "...")` | Truncates a string to the specified maximum length, optionally adding a suffix. |
| `removeDigits(value)` | Removes all numeric digits from a string. |
| `keepDigits(value)` | Keeps only numeric digits from a string. |
| `removeLetters(value)` | Removes all letters from a string. |
| `reverseWords(value)` | Reverses the order of words in a string. |
| `removePrefix(value, prefix)` | Removes the specified prefix if present. |
| `removeSuffix(value, suffix)` | Removes the specified suffix if present. |
| `lines(value)` | Splits a string into lines. |
| `words(value)` | Splits a string into words. |
| `equalsIgnoreCase(a, b)` | Compares two strings without considering case. |
| `padCenter(value, width, padding = ' ')` | Centers a string by padding both sides. |
| `slugify(value)` | Converts a string into a URL-friendly slug. |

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

### 🧮 Arrays

| Method | Description |
|---|---|
| `first(items)` | Gets the first element of a collection, or the default value if empty. |
| `last(items)` | Gets the last element of a collection, or the default value if empty. |
| `sort(items)` | Returns a sorted array in ascending order. |
| `sortDescending(items)` | Returns a sorted array in descending order. |
| `unique(items)` | Returns an array containing distinct elements. |
| `reverseArray(items)` | Returns an array with elements in reverse order. |
| `concatArrays(arrays)` | Concatenates multiple arrays into one array. |
| `slice(items, start, length)` | Extracts a section of an array. |
| `take(items, count)` | Gets the specified number of elements from the beginning. |
| `skip(items, count)` | Skips the specified number of elements. |
| `fill(length, value)` | Creates an array filled with the specified value. |
| `createArray(length, generator)` | Creates an array using a function that generates each element from its index. |
| `arrayContains(items, value)` | Checks whether an array contains a value. |
| `arrayIndexOf(items, value)` | Gets the index of the first matching element. |
| `arrayLastIndexOf(items, value)` | Gets the index of the last matching element. |
| `distinctBy(items, selector)` | Returns distinct elements based on a selected key. |
| `flatten(items)` | Flattens a collection of collections into one array. |
| `resize(items, size)` | Resizes an array to the specified length. |
| `shuffleArray(items)` | Returns a randomly shuffled array. |
| `removeAtArray(items, index)` | Returns a new array with the element at the specified index removed. |
| `insertArray(items, index, value)` | Returns a new array with an element inserted at the specified index. |
| `arrayLength(items)` | Gets the length of an array. |

### 📦 Collections

| Method | Description |
|---|---|
| `count(items)` | Gets the number of elements in a collection. |
| `contains(items, value)` | Checks whether a collection contains a value. |
| `indexOf(items, value)` | Gets the index of a value in an `IList<T>`. |
| `shuffle(items)` | Randomly shuffles an `IList<T>` in place. |
| `randomItem(items)` | Gets a random item from an `IReadOnlyList<T>`. |

### 📚 Stacks

| Method | Description |
|---|---|
| `newStack<T>()` | Creates an empty stack. |
| `newStack<T>(items)` | Creates a stack from an enumerable collection. |
| `push(stack, value)` | Adds an item to the top of the stack. |
| `pop(stack)` | Removes and returns the item at the top of the stack. |
| `peekStack(stack)` | Returns the item at the top without removing it. |
| `stackCount(stack)` | Gets the number of items in the stack. |
| `stackIsEmpty(stack)` | Checks whether the stack is empty. |
| `clearStack(stack)` | Removes all items from the stack. |
| `stackToArray(stack)` | Converts the stack to an array. |

### 🚶 Queues

| Method | Description |
|---|---|
| `newQueue<T>()` | Creates an empty queue. |
| `newQueue<T>(items)` | Creates a queue from an enumerable collection. |
| `enqueue(queue, value)` | Adds an item to the end of the queue. |
| `dequeue(queue)` | Removes and returns the item at the front of the queue. |
| `peekQueue(queue)` | Returns the item at the front without removing it. |
| `queueCount(queue)` | Gets the number of items in the queue. |
| `queueIsEmpty(queue)` | Checks whether the queue is empty. |
| `clearQueue(queue)` | Removes all items from the queue. |
| `queueToArray(queue)` | Converts the queue to an array. |

### 📋 Lists

| Method | Description |
|---|---|
| `newList<T>()` | Creates an empty list. |
| `newList<T>(items)` | Creates a list initialized with the specified collection. |
| `add(list, value)` | Adds an element to a list. |
| `addRange(list, items)` | Adds multiple elements to a list. |
| `remove(list, value)` | Removes the first matching element. Returns whether removal succeeded. |
| `removeAt(list, index)` | Removes and returns the element at the specified index. |
| `insertAt(list, index, value)` | Inserts an element at the specified index. |
| `clearList(list)` | Removes all elements from a list. |
| `reverseList(list)` | Reverses a list in place. |
| `sortList(list)` | Sorts a list in place. |
| `shuffleList(list)` | Randomly shuffles a list in place. |
| `listContains(list, value)` | Checks whether a list contains a value. |
| `listIndexOf(list, value)` | Gets the index of the first matching element. |
| `listCount(list)` | Gets the number of elements in a list. |
| `listToArray(list)` | Converts a list into an array. |
| `filterList(list, predicate)` | Returns elements that satisfy the specified condition. |
| `mapList(list, selector)` | Transforms list elements into a new list. |
| `find(list, predicate)` | Gets the first element matching the specified condition. |
| `removeDuplicates(items)` | Returns a list containing distinct elements. |

### 📖 Dictionaries

| Method | Description |
|---|---|
| `newDictionary<TKey, TValue>()` | Creates an empty dictionary. |
| `newDictionary<TKey, TValue>(items)` | Creates a dictionary initialized with the specified entries. |
| `setValue(dictionary, key, value)` | Adds or updates a dictionary entry. |
| `getValue(dictionary, key)` | Gets the value associated with a key, or the default value if unavailable. |
| `getOrDefault(dictionary, key, defaultValue)` | Gets a value or returns the specified fallback value. |
| `hasKey(dictionary, key)` | Checks whether a dictionary contains a key. |
| `hasValue(dictionary, value)` | Checks whether a dictionary contains a value. |
| `removeKey(dictionary, key)` | Removes an entry by key. |
| `keys(dictionary)` | Gets all dictionary keys as an array. |
| `values(dictionary)` | Gets all dictionary values as an array. |
| `dictionaryCount(dictionary)` | Gets the number of dictionary entries. |
| `clearDictionary(dictionary)` | Removes all dictionary entries. |
| `merge(first, second)` | Merges two dictionaries into a new dictionary. |
| `copyDictionary(dictionary)` | Creates a copy of a dictionary. |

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
| `appendLine(path, value)` | Appends text followed by a newline to a file. |
| `readFirstLine(path)` | Reads the first line of a file, or returns an empty string if the file has no lines. |
| `readLastLine(path)` | Reads the last line of a file, or returns an empty string if the file has no lines. |
| `createFileIfNotExists(path)` | Creates an empty file only if it does not already exist. |
| `createFolderIfNotExists(path)` | Creates a directory if it does not already exist. |
| `fileCreated(path)` | Gets the file's creation date and time. |
| `fileModified(path)` | Gets the file's last modification date and time. |
| `getFilesRecursive(path)` | Gets all files in a directory and its subdirectories. |
| `getFoldersRecursive(path)` | Gets all subdirectories recursively. |
| `readFileOrDefault(path, fallback = "")` | Reads all text from a file, or returns the fallback if the file cannot be read. |
| `getEnv(name, fallback = "")` | Gets an environment variable, or returns the fallback if it is not set. |

### ⚡ Async & Tasks

| Method | Description |
|---|---|
| `delay(milliseconds)` | Returns a task that completes after the specified number of milliseconds. |
| `delay(time, cancellationToken)` | Asynchronously waits for a specified `TimeSpan`, with cancellation support. |
| `runAsync(action)` | Executes an action asynchronously. |
| `runAsync(function)` | Executes a function asynchronously and returns its result. |
| `isCompleted(task)` | Checks whether a task has completed. |
| `isRunning(task)` | Checks whether a task is currently running. |
| `isCanceled(task)` | Checks whether a task was canceled. |
| `isFaulted(task)` | Checks whether a task completed with an exception. |
| `taskStatus(task)` | Gets the current status of a task. |
| `wait(task)` | Synchronously waits for a task to complete. |
| `waitTimeout(task, timeout)` | Waits for a task up to the specified timeout. |
| `waitAll(tasks)` | Waits for all specified tasks to complete. |
| `waitAny(tasks)` | Waits until any specified task completes. |
| `newCancellation()` | Creates a new `CancellationTokenSource`. |
| `cancel(source)` | Requests cancellation through a cancellation token source. |
| `isCancellationRequested(token)` | Checks whether cancellation has been requested. |
| `readFileAsync(path)` | Asynchronously reads all text from a file. |
| `writeFileAsync(path, content)` | Asynchronously writes text to a file. |
| `appendFileAsync(path, content)` | Asynchronously appends text to a file. |
| `readBytesAsync(path)` | Asynchronously reads a file into a byte array. |
| `writeBytesAsync(path, bytes)` | Asynchronously writes bytes to a file. |
| `readLinesAsync(path)` | Asynchronously reads all lines from a file. |
| `readStreamAsync(stream)` | Asynchronously reads a stream into a string. |
| `writeStreamAsync(stream, content)` | Asynchronously writes text to a stream. |
| `retryAsync(action, attempts)` | Retries an asynchronous operation a specified number of times. |
| `timeoutAsync(task, timeout)` | Applies a timeout to an asynchronous operation. |
| `forEachAsync(items, action)` | Executes an asynchronous operation sequentially for each item. |
| `parallelForEachAsync(items, action)` | Executes asynchronous operations concurrently for each item. |
| `parallelForEachAsync(items, action, maxConcurrency)` | Executes asynchronous operations with a maximum concurrency limit. |
| `writeLinesAsync(path, lines)` | Asynchronously writes a collection of lines to a file. |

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

### 🔍 Additional Validation

| Method | Description |
|---|---|
| `isHex(value)` | Checks whether a string contains only hexadecimal characters. |
| `isIPAddress(value)` | Checks whether a string represents a valid IP address. |
| `isIPv4(value)` | Checks whether a string represents an IPv4 address. |
| `isIPv6(value)` | Checks whether a string represents an IPv6 address. |
| `isPositive(value)` | Checks whether a number is greater than zero. |
| `isNegative(value)` | Checks whether a number is less than zero. |
| `isEven(value)` | Checks whether an integer is even. |
| `isOdd(value)` | Checks whether an integer is odd. |
| `isBetween(value, min, max)` | Checks whether a number is within the specified range. |
| `isAlpha(value)` | Checks whether a string contains only letters. |
| `isAlphaNumeric(value)` | Checks whether a string contains only letters and numbers. |
| `isDigits(value)` | Checks whether a string contains only digits. |
| `isUpper(value)` | Checks whether a string contains only uppercase letters. |
| `isLower(value)` | Checks whether a string contains only lowercase letters. |
| `isNullOrDefault(value)` | Checks whether a value is null or equal to its default value. |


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
| `tryFromJson<T>(json, out result)` | Attempts to deserialize JSON into the specified type. Returns `false` if the JSON is null or invalid. |
| `tryFromJson<T>(json, typeInfo, out result)` | Attempts to deserialize JSON using source-generated metadata. |
| `readJsonOrDefault<T>(file, fallback)` | Reads and deserializes a JSON file, or returns the fallback if reading or deserialization fails. |
| `readJsonOrDefault<T>(file, fallback, typeInfo)` | Reads JSON using source-generated metadata, or returns the fallback if reading or deserialization fails. |

### 📄 XML

| Method | Description |
|---|---|
| `newXml()` | Creates a new XML document. |
| `newXml(rootName)` | Creates a new XML document with a specified root element. |
| `parseXml(xml)` | Parses an XML string into an `XDocument`. |
| `readXml(path)` | Reads an XML document from a file. |
| `writeXml(path, document)` | Writes an XML document to a file. |
| `xmlToString(document)` | Converts an XML document into a string. |
| `xmlGet(element, name)` | Gets a child element by name. |
| `xmlGetDescendants(element, name)` | Gets all descendant elements matching a name. |
| `xmlGetRoot(document)` | Gets the root element of an XML document. |
| `xmlGetParent(element)` | Gets the parent element. |
| `xmlGetAttribute(element, name)` | Gets an attribute by name. |
| `xmlSetAttribute(element, name, value)` | Sets or updates an attribute. |
| `xmlAddAttribute(element, name, value)` | Adds an attribute to an element. |
| `xmlRemoveAttribute(element, name)` | Removes an attribute from an element. |
| `xmlAdd(element, child)` | Adds a child element. |
| `xmlAddElement(element, name, value)` | Creates and adds a child element with a value. |
| `xmlRemove(element)` | Removes an XML element. |
| `xmlRemoveElements(element, name)` | Removes child elements matching a name. |
| `xmlChildren(element)` | Gets the direct child elements. |
| `xmlElements(element)` | Gets the child elements. |
| `xmlCount(element)` | Gets the number of child elements. |
| `xmlExists(element, name)` | Checks whether a child element exists. |
| `xmlToDictionary(element)` | Converts XML child elements into a dictionary. |
| `validateXml(xml)` | Checks whether an XML string is valid. |
| `formatXml(xml)` | Formats XML with indentation. |
| `minifyXml(xml)` | Removes unnecessary XML formatting whitespace. |
| `xmlSelect(element, xpath)` | Selects XML nodes using an XPath expression. |
| `xmlSelectSingle(element, xpath)` | Selects the first matching XML node using XPath. |
| `serializeXml(value)` | Serializes an object into XML using `XmlSerializer`. |
| `deserializeXml<T>(xml)` | Deserializes XML into the specified type. |
| `readXmlAsync(path)` | Asynchronously reads an XML document from a file. |
| `writeXmlAsync(path, document)` | Asynchronously writes an XML document to a file. |
| `newXmlElement(name)` | Creates a new XML element with the specified name. |
| `newXmlElement(name, value)` | Creates a new XML element with the specified name and value. |
| `parseXmlElement(xml)` | Parses an XML string into an `XElement`. |
| `xmlString(document)` | Converts an XML document into a string. |
| `xmlString(element)` | Converts an XML element into a string. |
| `xmlValue(element, name)` | Gets the value of a child element by name. |
| `xmlAttribute(element, name)` | Gets the value of an attribute by name. |
| `xmlSet(element, name, value)` | Sets the value of a child element, creating it if it does not exist. |
| `xmlDescendants(element, name)` | Gets all descendant elements matching the specified name. |
| `xmlRoot(document)` | Gets the root element of an XML document. |
| `xmlParent(element)` | Gets the parent element of an XML element. |
| `isValidXml(xml)` | Checks whether an XML string is valid and well-formed. |
| `xmlSelectAll(element, xpath)` | Selects all XML elements matching the specified XPath expression. |
| `getXmlAsync(url)` | Asynchronously retrieves XML content from a URL and returns it as a formatted XML string. |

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
| `downloadFile(url, destination)` | Downloads a URL directly to a file using streaming. |
| `downloadFile(url, destination, cancellationToken)` | Downloads a URL to a file using streaming with cancellation support. |
| `status(url)` | Gets the HTTP status code returned by a URL. |
| `headers(url)` | Gets the response headers as a string array. |
| `isOnline(url)` | Checks whether a URL responds with a successful HTTP status code. |
| `isHttp(url)` | Checks whether a URL uses the HTTP scheme. |
| `isHttps(url)` | Checks whether a URL uses the HTTPS scheme. |
| `host(url)` | Gets the hostname from an absolute URL. Returns `null` if invalid. |
| `timeout` | Gets or sets the shared HTTP client's request timeout. |
| `userAgent` | Gets or sets the shared HTTP client's User-Agent header. |
| `baseAddress` | Gets or sets the shared HTTP client's base address. |

### CancellationToken overloads

The following HTTP methods support cancellation through a `CancellationToken`:

| Method | Description |
|---|---|
| `post(url, content, cancellationToken)` | Sends an HTTP POST request with JSON content. |
| `put(url, content, cancellationToken)` | Sends an HTTP PUT request with JSON content. |
| `patch(url, content, cancellationToken)` | Sends an HTTP PATCH request with JSON content. |
| `delete(url, cancellationToken)` | Sends an HTTP DELETE request. |
| `head(url, cancellationToken)` | Sends an HTTP HEAD request. |
| `send(method, url, content, contentType, cancellationToken)` | Sends a custom HTTP request. |
| `download(url, cancellationToken)` | Downloads a URL as a string. |
| `downloadBytes(url, cancellationToken)` | Downloads a URL as a byte array. |
| `status(url, cancellationToken)` | Gets the HTTP status code. |
| `headers(url, cancellationToken)` | Gets the response headers. |
| `isOnline(url, cancellationToken)` | Checks whether a URL responds successfully. |
| `getJson<T>(url, cancellationToken)` | Gets and deserializes a JSON response. |
| `postJson<T>(url, data, cancellationToken)` | Sends JSON data and deserializes the response. |
| `getStringAsync(url, cancellationToken)` | Gets the response body as a string. |
| `getBytesAsync(url, cancellationToken)` | Gets the response body as a byte array. |
| `getResponseAsync(url, cancellationToken)` | Gets an HTTP response without buffering its content. |

### Authentication

| Method | Description |
|---|---|
| `setBearerToken(token)` | Sets the shared HTTP client's Bearer authentication token. |
| `clearBearerToken()` | Removes the shared HTTP client's Bearer authentication token. |
| `bearerToken` | Gets the currently configured Bearer token. |

### Headers

| Method | Description |
|---|---|
| `setHeader(name, value)` | Sets a default HTTP request header on the shared HTTP client. |
| `removeHeader(name)` | Removes a default HTTP request header. |
| `getHeader(name)` | Gets a default HTTP request header, or returns `null` if it is not set. |

### 🌐 Networking

| Method | Description |
|---|---|
| `networkAvailable()` | Checks whether a network connection is available. |
| `hostName` | Gets the local computer's hostname. |
| `getHostAddresses(host)` | Asynchronously resolves a hostname into IP addresses. |
| `getHostEntry(host)` | Asynchronously retrieves DNS information for a hostname. |
| `getLocalIP()` | Gets a local IP address. |
| `parseIP(value)` | Parses a string into an `IPAddress`. |
| `tryParseIP(value, out address)` | Attempts to parse a string into an IP address without throwing an exception. |
| `pingAsync(host)` | Asynchronously sends a ping request to a host. |
| `isPortOpenAsync(host, port)` | Checks whether a TCP port is accepting connections. |
| `createTcpClient()` | Creates a new TCP client. |
| `connectTcpAsync(client, host, port)` | Asynchronously connects a TCP client to a server. |
| `sendTcpAsync(client, data)` | Asynchronously sends data through a TCP connection. |
| `receiveTcpAsync(client)` | Asynchronously receives data through a TCP connection. |
| `closeTcp(client)` | Closes a TCP client connection. |
| `createUdpClient()` | Creates a new UDP client. |
| `sendUdpAsync(client, data, host, port)` | Asynchronously sends a UDP datagram to a destination. |
| `receiveUdpAsync(client)` | Asynchronously receives a UDP datagram. |
| `closeUdp(client)` | Closes a UDP client. |
| `getNetworkInterfaces()` | Gets the available network interfaces. |
| `getNetworkInterfaceDetails()` | Gets detailed information about network interfaces. |
| `getJson<T>(url)` | Sends an HTTP GET request and deserializes the JSON response into the specified type. |
| `postJson<T>(url, data)` | Sends JSON data through HTTP POST and deserializes the response into the specified type. |
| `getResponseAsync(url)` | Sends an HTTP request and returns the HTTP response. |
| `getStringAsync(url)` | Sends an HTTP request and returns the response body as a string. |
| `getBytesAsync(url)` | Sends an HTTP request and returns the response body as bytes. |
| `queryString(parameters)` | Converts key-value pairs into a URL query string. |
| `buildUrl(url, parameters)` | Builds a URL with the specified query parameters. |
| `resolveHostAsync(hostname)` | Asynchronously resolves a hostname into an array of IP addresses. |
| `resolveHostStringsAsync(hostname)` | Asynchronously resolves a hostname into an array of IP address strings. |
| `localIP` | Gets the local computer's IPv4 address, excluding loopback addresses. |
| `newTcpClient()` | Creates a new TCP client. |
| `connectTcpAsync(host, port)` | Asynchronously connects to a server and returns the connected TCP client. Disposes the client if the connection fails. |
| `newUdpClient()` | Creates a new UDP client. |
| `networkInterfaces()` | Gets the names of all available network interfaces. |
| `networkDetails()` | Gets detailed information about network interfaces, including their names, types, and operational statuses. |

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

### 🗜️ Compression

| Method | Description |
|---|---|
| `gzip(data)` | Compresses a byte array using GZip and returns the compressed bytes. |
| `ungzip(data)` | Decompresses GZip-compressed bytes. |
| `deflate(data)` | Compresses a byte array using Deflate and returns the compressed bytes. |
| `inflate(data)` | Decompresses Deflate-compressed bytes. |
| `gzipString(value)` | Compresses a UTF-8 string using GZip and returns a Base64-encoded string. |
| `ungzipString(value)` | Decodes and decompresses a Base64-encoded GZip string. |
| `compressedSize(data)` | Gets the size in bytes of the data after GZip compression. |
| `compressionRatio(original, compressed)` | Calculates the compressed size as a percentage of the original size. |

### 🔗 Tuples

| Method | Description |
|---|---|
| `pair(first, second)` | Creates a tuple containing two values. |
| `triple(first, second, third)` | Creates a tuple containing three values. |
| `quad(a, b, c, d)` | Creates a tuple containing four values. |
| `swap(first, second)` | Returns a tuple with the two values swapped. |
| `duplicate(value)` | Creates a tuple containing the same value twice. |
| `zipPair(first, second)` | Creates a tuple containing two values. |
| `withIndex(value, index)` | Creates a tuple containing a value and its index. |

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

- **Stacks:** Stacks use last-in, first-out (LIFO) order. `pop` and `peekStack` throw an `InvalidOperationException` if the stack is empty.
- **Queues:** Queues use first-in, first-out (FIFO) order. `dequeue` and `peekQueue` throw an `InvalidOperationException` if the queue is empty.
- **Compression:** `gzip` and `deflate` return byte arrays. `gzipString` returns Base64 text so compressed string data can be stored or transferred as text. `compressionRatio` returns a percentage, where values below 100 indicate a smaller compressed size.
- **File lines:** `readFirstLine` and `readLastLine` return an empty string when the file contains no lines. File and directory operations can throw standard .NET I/O exceptions.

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
