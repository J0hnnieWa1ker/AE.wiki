Slider
    r=effect("Right Channel")("Slider");
    l=effect("Left Channel")("Slider");
    if (r > l){r}
    else {-l}
Copies
    thisComp.layer("Audio Amplitude").effect("Both Channels")("Slider")
Rotation
    temp = thisComp.layer("Audio Amplitude").effect("Side")("Slider");temp
Position
    temp = thisComp.layer("Audio Amplitude").effect("Side")("Slider")*5;
    [temp+960, 540]