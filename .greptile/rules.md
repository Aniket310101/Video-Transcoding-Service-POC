# Transcoding review rules

## FFmpeg invocation

Do not interpolate user-controlled strings into a shell.

Bad:

```ts
exec(`ffmpeg -i "${inputPath}" -metadata title="${fileName}" ...`);
```

Good:

```ts
spawn('ffmpeg', ['-i', inputPath, '-metadata', `title=${fileName}`]);
```

## Logging

Use a structured logger. `console.log` in request handlers is a rule violation.
