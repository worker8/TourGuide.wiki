# Future Features:
## TourGuide Class itself:
- Able to use one instance of TourGuide throughout a Tour. So that we can do:

        mTutorialHandler = TourGuide.init(this).with(TourGuide.Technique.Click)
                .setPointer(pointer)
                .setToolTip(toolTip)
                .setOverlay(null)
                .playOn(button);
        button.setOnClickListener(new View.OnClickListener(){
            @Override
            public void onClick(View view) {
                mTutorialHandler.cleanUp();
                mTutorialHandler.playOn(button2); // It is currently buggy to do this, using another instance of TourGuide is the correct way now
            }
        });
- `TourGuide.isFirstTimeUser()` and `TourGuide.setFirstTimeUser(boolean)`: https://github.com/worker8/TourGuide/issues/1

## Overlay Features:
- Overlay: Add reveal effect for the circle overlay, reference project: https://github.com/itzikBraun/TutorialView
- Overlay: Add an optional/customizable dismiss button on an Overlay
- Overlay: for long press gesture, when finger is held down, show a timer that is counting down, so users have a visual feedback saying that "this button is responding, you just need to hold it longer"

## ToolTip Features:
- ToolTip: Make ToolTip accept custom layout, for example:
  toolTip.setCustomToolTipLayout(R.layout.sample_layout), so user will have no
restriction on how the tooltip should look like
- ToolTip: add little arrow pointing to targetted button

## Pointer Features:
- Pointer: animate shadow to give an illusion of elevation, when button is big (high elevation), shadow should be big and faded, when button is smaller (low elevation), shadow should be small and darken. Reference: http://i.imgur.com/pEevcJ5.png
- Pointer: Add option to let user input their own Pointer, for example:
  pointer.setCustomPointerLayout(R.layout.sample_pointer_layout)
- Pointer: Add more default Pointer animation to indicate actions like:
  long press, double click, swiping, double finger tapping etc.

# Stability
- Add some tests
- Figure out how to use test to automate memory leak checking (currently it's done manually by checking MemoryLeakTestActivity)

# Todo:
- Compile example app as release build to be submitted to google playstore
- Promote snapshot into release build into maven