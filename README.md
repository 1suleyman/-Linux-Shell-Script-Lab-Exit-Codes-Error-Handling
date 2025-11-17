# 🧯 Linux Shell Script Lab – Exit Codes & Error Handling

In this lab, I learned how **exit statuses work in Linux**, how to retrieve them using `$?`, and why they matter when building reliable shell scripts.
I also debugged scripts that failed with specific exit codes and updated an automation script to exit intentionally with a **custom exit code** when errors occur.

---

## 📋 Lab Overview

**Goal:**

* Understand Linux **exit statuses**
* Retrieve exit codes using `$?`
* Diagnose script failures using return codes like **0**, **127**, **126**, etc.
* Update an existing script to return a **custom exit code (25)** when a launch fails

**Learning Outcomes:**

* Recognize meaning of common exit codes (`0`, `1`, `126`, `127`)
* Use `$?` to read the exit code of the last executed command
* Debug failing scripts using exit statuses
* Add explicit `exit <code>` statements to scripts for better error handling

---

## 🛠 Step-by-Step Journey

### Step 1 — Check Exit Status of `uptime`

Ran:

```bash
uptime
echo $?
```

Output:

```
0
```

✅ **Exit Code 0 = Command executed successfully.**

---

### Step 2 — Check Exit Status for an Invalid Command

Ran:

```bash
nnap
echo $?
```

Output:

```
127
```

❗ **Exit Code 127 = Command not found.**
This means the shell couldn’t locate the command anywhere in `$PATH`.

---

### Step 3 — Test the `create-rocket2.sh` Script

Script path:

```
/home/bob/create-rocket2.sh
```

Initially tried:

```bash
/home/bob/create-rocket2.sh Jupiter-mission
```

Result:

```
command not found
echo $?
127
```

Then ran using Bash (correct interpreter):

```bash
bash /home/bob/create-rocket2.sh Jupiter-mission
echo $?
```

Exit status:

```
127
```

❗ Same result: script contains errors or refers to missing commands.

---

### Step 4 — Update the `create-and-launch-rocket` Script

Goal:
**If the rocket launch fails, exit the script with exit code 25.**

Edited script (`/home/bob/create-and-launch-rocket`) using `vi` and added:

```bash
if [ "$rocket_status" = "failed" ]
then
    rocket-debug
    exit 25
fi
```

Saved using:

```
:wq
```

Now, if the rocket’s status is **failed**, the script returns:

```
exit code 25
```

✅ This allows external automation tools (like CI/CD pipelines) to properly detect failures.

---

## 🧠 Key Concepts Reinforced

| Exit Code | Meaning                                 |
| --------- | --------------------------------------- |
| **0**     | Success                                 |
| **1**     | General error                           |
| **126**   | Command found but **not executable**    |
| **127**   | Command **not found**                   |
| **25**    | *Custom exit code* added by user/script |

---

### 🔍 Why Exit Codes Matter

* They help automation tools detect failures
* They allow conditional logic in scripts
* They provide insight into what went wrong
* Scripts become easier to debug and maintain

---

## 🧩 Useful Commands

| Purpose                     | Command           |
| --------------------------- | ----------------- |
| Print exit status           | `echo $?`         |
| Run script with interpreter | `bash script.sh`  |
| Force custom exit           | `exit <number>`   |
| Debug command availability  | `which <command>` |

---

## 💡 Notes / Tips

* Always check `$?` immediately after running a command — running anything else resets it.
* Use **custom exit codes** for meaningful error reporting in DevOps automation.
* A script lacking execute permissions can trigger **126**.
* A mistyped command nearly always returns **127**.
* Add explicit `exit` statements in scripts to control execution flow.

---

## 🏁 End of Lab

This lab clarified how Linux exit statuses work and how to use them effectively when writing fault-tolerant scripts. I now know how to:

✅ Retrieve exit codes with `$?`
✅ Interpret the most common error codes
✅ Debug broken scripts using return values
✅ Implement **custom exit codes** in Bash for clearer automation logic
