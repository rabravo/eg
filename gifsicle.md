# gifsicle

create an animated GIF from a set of GIF frames with a 500ms delay

    gifsicle --colors 256 --delay 50 frame1.gif frame2.gif frame3.gif > animation.gif


convert a directory of JPEG files to GIFs then combine into animation

    for jpgFile in *.jpeg; do
      gifFile="${jpgFile%.*}.gif"
      if [ ! -f "$gifFile" ]; then
        convert "$jpgFile" "$gifFile"
      fi
      concat="$concat $gifFile"
    done
    gifsicle --colors 256 --delay 50 $concat > animation.gif


optimize an existing GIF

    gifsicle -O2 input.gif -o output.gif


extract a single frame (frame 0) from an animated GIF

    gifsicle input.gif '#0' > frame0.gif


loop an animation a fixed number of times (3)

    gifsicle --loop=3 input.gif -o output.gif

