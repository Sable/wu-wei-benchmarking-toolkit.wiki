Wu provides custom platform information by the command `wu platform`.  With specific platform information, the benchmark results can be correctly compared or verified.

There are three steps to add local platform information.

### Step 1: Save local platform information

```
mkdir platform/mbp-username
wu platform > platform/mbp-username/platform.json
--  Please give a short name to your computer
--  (For example, mbp-2011 / win-user / linux-fans)
    Enter name:     <--- type a short name
```


### Step 2: Modify `.wu/setup.json`

- Open `.wu/setup.json`
- Change the platform field as follows

```
{
    "platform": "mbp-username"
}
```
***Note:*** the name of the platform should be the same as the folder name in Step 1.

### Step 3: Verify

Try `wu list` to check the result like :

```
Current platform: mbp-username
...
```

Successfully done.