# Eye-tracking

## Visual Lab

The eye-tracker in the Visual Lab is an EyeLink 1000.  

### Setup 

1. Plug the power cord into the eye-tracker and turn the EyeLink computer (located under the desk under the blue computer) on.

    <img src="https://github.com/Affect-Learning-Decisions-Lab/LabGuide/blob/main/media/eyetracking/visual_lab_camera_setup.jpeg" width="400">

    <img src="https://github.com/Affect-Learning-Decisions-Lab/LabGuide/blob/main/media/eyetracking/visual_lab_eyelink_computer.jpg" width="400">  

2. Check that the following options are selected on the `Camera setup` and `Set options`.  
   The mouse and keyboard that are connected to the EyeLink computer are identified with a sticker.  

    <img src="https://github.com/Affect-Learning-Decisions-Lab/LabGuide/blob/main/media/eyetracking/visual_lab_camera_setup.jpeg" width="800">  

    <img src="https://github.com/Affect-Learning-Decisions-Lab/LabGuide/blob/main/media/eyetracking/visual_lab_set_options.jpeg" width="800"> 

3. Once the participant is sitting on the chair in front of the eye-tracker, ajust the height of the chair so that the participant's forehead is positioned correctly on the forehead part. **Then**, adjust the chin holder. 


4. Adjust the eye-tracker. 

- Make sure that the eyetracker is positioned correctly on the stickers. **Do not move the eyetracker unless you are unable to get a good signal**.    

<img src="https://github.com/Affect-Learning-Decisions-Lab/LabGuide/blob/main/media/eyetracking/visual_lab_stickers_position.jpeg" width="200">   

- Adjust the **angle** of the eye-tracker so that the right eye is clearly visible. The left eye should be out of frame. Ideally, the eye-tracker should not be too angled. Don't worry if the nose is in the shot.  
- Adjust the lens **focus** so that the eye is as focused as possible. Focusing on eyelashes is a good way to achieve this.    
- Click on "**Auto Threshold**" for an automatic adjustment of pupil and corneal (= glint) thresholds. If needed, you can then adjust manually with the corresponding arrows.

<img src="https://github.com/Affect-Learning-Decisions-Lab/LabGuide/blob/main/media/eyetracking/visual_lab_pupil_corneal.jpeg" width="200"> 


### Calibration and validation

When the calibration message (e.g., `-----CALIBRATION`) is printed to the terminal, execute the following steps (on either the EyeLink or the experimental/host computer keyboard):

1. Press `C` or click on `calibration` to start the calibration.
2. Accept the first fixation by pressing the space bar. The remaining calibration points will unfold automatically. If you press on the space bar after having accepted the first fixation point, you will need to manually accept each remaining point by pressing the space bar.
3. If the calibration was successful, press `V` or click on `validation` to start the validation.
4. Accept the first fixation by pressing the space bar. The remaining validation points will unfold automatically. If you press on the space bar after having accepted the first fixation point, you will need to manually accept each remaining point by pressing on the space bar. Press `Enter` to accept the validation.  
5. Return to the task by pressing `Esc`.

> [!TIP]
> Use the `Backspace` key in the middle of a calibration/validation sequence to redo data collection for the last or last few points collected.

> [!NOTE]  
> Validation only serves to establish the accuracy of the calibration model and does not have any actual impact on the calibration.  

#### Troubleshooting

If the calibration is not working ("NO PUPIL" or "MOVING"), try the following in this order:
- If you have not already, try "Auto Threshold" parameters
- Try moving the eye-tracker backward or forward
- In "Set Options", select the 5-point (or 3-point) calibration instead of 9
- In "Set Options", set "Illuminator Power" to 75% (you will have to adjust threshold parameters again)
- In "Camera Setup", try decreasing the sampling rate to 500

> [!NOTE]  
> Remember to reset the parameters to what they were before for the next participant (unless the eye-tracker has been turned off in the meantime).

## MRI

The eye-tracker in the MRI is an Eyelink 1000 Plus.  

### Setup

1. Turn on the eye-tracking switch.

The mouse and keyboard that are connected to the EyeLink computer are identified with a sticker.  

2. Make sure the camera is positioned correctly and that the eye is in focus. Adjusting either will require two people: one at the eye-tracker making adjustments, and one person in the control room (or in the MRI room if you've mirrored the eye-tracker screen to the screen facing inside the MRI room) to tell you what to adjust. 

> [!TIP]
> If the person giving you feedback on the eye-tracker position and focus is in the control room, it is easier for them to communicate with you through the mic. 


### Calibration and validation

When the calibration message (e.g., `-----CALIBRATION`) is printed to the terminal, execute the following steps (on either the EyeLink or the experimental/host computer keyboard):

1. Press `C` or click on `calibration` to start the calibration.
2. Accept the first fixation by pressing the space bar. The remaining calibration points will unfold automatically. If you press on the space bar after having accepted the first fixation point, you will need to manually accept each remaining point by pressing the space bar.
3. If the calibration was successful, press `V` or click on `validation` to start the validation.
4. Accept the first fixation by pressing the space bar. The remaining validation points will unfold automatically. If you press on the space bar after having accepted the first fixation point, you will need to manually accept each remaining point by pressing on the space bar. Press `Enter` to accept the validation.  
5. Return to the task by pressing `Esc`.

#### Troubleshooting

Calibration with the EyeLink 1000 Plus usually works quite well compared to the EyeLink 1000. If the calibration is not working ("NO PUPIL" or "MOVING"), try the following in this order:
- If you have not already, try "Auto Threshold" parameters
- Try adjusting the focus
- In "Set Options", select the 5-point (or 3-point) calibration instead of 9
- In "Camera Setup", try decreasing the sampling rate to 500