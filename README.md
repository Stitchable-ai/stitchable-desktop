# Stitchable Desktop

Stitchable is a desktop AI agent for making videos with code. Describe the video
you want, work with your files in a focused desktop workspace, and turn ideas
into editable, programmatic video projects.

Stitchable combines a conversational AI workspace with code generation, local
media tools, timeline editing, and video export—so a project remains editable
instead of becoming a one-off generated clip.

## Download

Signed desktop builds and release notes are published on the
[Stitchable Desktop Releases page](https://github.com/Stitchable-ai/stitchable-desktop/releases).

## What you can do

- Plan and create video projects through a chat-based workspace.
- Write and run project code alongside the conversation.
- Work with media files, captions, transcription, voice, music, and timeline-based edits.
- Keep projects in an editable `.kdv` timeline format and export finished video.
- Bring your own Claude, OpenAI, or local Ollama model.

## Examples

Public examples and starter material are available in
[examples/](examples/). They are synchronized to the public release repository
whenever they change.

## Status

Stitchable is under active development. Download builds from the Releases page
and expect the product, supported workflows, and examples to evolve quickly.

## License

Stitchable is proprietary software. This repository publishes product information,
examples, and release downloads; the application source code is not open source.

## Linux installation

Install the downloaded `.deb` with `sudo apt install ./<package-file>.deb`.
APT needs access to a working repository for your distribution to fetch missing
system libraries, including WebKitGTK and the app indicator library. Inspect the
complete list with `dpkg-deb --field ./<package-file>.deb Depends`.

On a locked-down machine, use an approved internal APT mirror or stage the full
dependency set from a connected machine running the same distribution release
and architecture. The app's `.deb` alone is not an offline installation kit.
An AppImage bundles more libraries but still needs a compatible Linux desktop.
