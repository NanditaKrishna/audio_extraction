# Audio Extraction Script

This script extracts audio from video files using the `moviepy` library.

## Requirements

- Python 3.x
- [moviepy](https://zulko.github.io/moviepy/)

Install dependencies with:
```sh
pip install moviepy
```

## Usage

Run the script from the command line:

```sh
python audio_extraction.py <video_file> [output_file]
```

- `<video_file>`: Path to the input video file (e.g., `input.mp4`)
- `[output_file]` (optional): Path for the output audio file (e.g., `output_audio.mp3`). If not provided, the output will be named `<video_file>_audio.mp3`.

### Examples

Extract audio with default output name:
```sh
python audio_extraction.py input.mp4
```

Extract audio with custom output name:
```sh
python audio_extraction.py input.mp4 my_audio.mp3
```

## Notes

- The script will print an error if the input video file does not exist.
- Extracted audio is saved in MP3 format.

## License

MIT License