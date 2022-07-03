# Requirements

To run this project on your computer (or on a cloud server), you'll need these installed:

* [NodeJS v16](https://nodejs.org/en/) (Other versions might work, this is the version it was developed with)
* [FFMPEG](https://ffmpeg.org/)

# Installation and Usage

Run the following commands in a terminal. Note that you can also download a previous version of the server on the [Releases](https://github.com/maxijonson/video-merger/releases) page.

```bash
# Clone the project
git clone https://github.com/maxijonson/video-merger.git
# or (SSH)
git clone git@github.com:maxijonson/video-merger.git

# Navigate to the project directory
cd video-merger

# Install dependencies
npm i

# Build the server
npm run build

# Start the server
npm start
```

If you're using the default configuration, the server will be running on port `3000`.