SwisTrack 4 is a software for tracking robots, humans, animals and objects using a camera or a recorded video as input source. It uses Intel's OpenCV library (4.5) for fast image processing and contains interfaces for USB cameras and AVI files.

SwisTrack is an open-source project hosted on GitHub. It is written in C++ and easily extensible through components (plug-ins).

# Main Window

The main window of SwisTrack consists of three parts:

* The <b>main display</b> in the center shows the current frame that is being processed. The frame can be displayed at (almost) all processing steps.
* The <b>component list</b> at the bottom shows the currently selected components and their status. At the right of this list, you'll find two buttons to add or remove components, and two buttons to change the order of the components.
* The <b>configuration panel</b> at the right allows you to configure the selected component.

In addition, SwisTrack shows a [[SwisTrack/The Timeline|timeline]] at the very bottom of the window.

![SwisTrack42](https://user-images.githubusercontent.com/24236067/159261389-449e51f7-246f-4431-87bf-72a85137ffcf.png)

# Component List

SwisTrack uses a list of so-called <b>components</b> to process images. Each component is in charge of a specific processing step, e.g. image acquisition, background subtraction, thresholding, or blob detection. Getting the right result is a matter of putting the right components together - in the right order, of course. Each component can be configured, and SwisTrack provides a great interface to do this in real time, while showing all intermediate processing results.

To add a component, click the <b>plus (+)</b> button on the right of the component list. A dialog will appear and allow you to select a component. Note that the available components are grouped by their category, and you'll often need a component of each category, in the order the categories are listed here.

Components are added to the end of your component list. To move them up and down, use the arrow buttons on the right side. To remove the selected component, simply click on the <b>minus (-)</b> button.

The component list consists of several columns which indicate the type and the state of the component. Next to the name of the component, a few columns are filled with <i>W</i>'s, <i>E</i>'s and <i>R</i>'s. Each of these columns corresponds to a <b>channel</b> (or a data structure), and the letters have the following meaning:
* <i>W</i>: The component is writing to this channel.
* <i>E</i>: The component is modifying (reading, then writing) this channel.
* <i>R</i>: The component reads from this channel, but doesn't change anything there.
Obviously, you first have to write something to a channel before you can read or modify it. Hence, if you look through each columns, all <i>E</i>'s and <i>R</i>'s should be below the <i>W</i>'s. If this isn't the case, then you either forgot to add a component or placed the components in the wrong order.

In the column right after the component name, you may also see some <i>T</i>'s. These components include a trigger mechanism (which may be active or not), i.e. they tell SwisTrack when to process the next frame. A setup must have at least one trigger.

## Configuring and Testing your Setup

Once your component list contains a valid setup, you can process one frame by pressing the <b>Step</b> button in the toolbar. This invokes each component in the order they are listed and displays the selected image (i.e. the output of the selected component). Once the frame is processed, the component list indicates the duration of each component, and perhaps error messages. (If you just added some components, it is quite likely that one or the other component will raise an error. You may have to configure them first.) Whenever an error occurs, SwisTrack stops the execution of the frame at that point and doesn't call the subsequent components.

When clicking on a component, SwisTrack displays its configuration panel on the right side of the window. You can now modify the settings and watch how this affects the image. Whenever you change a value, SwisTrack automatically performs a step - hence your modification becomes immediately visible on the screen.

As an advice, start at the top of your component list and configure the components in the order of execution. As the configuration heavily depends on component itself, refer to the online component documentation (link on the top of the configuration panel) for the meaning of each parameter.

While the <b>Step</b> button processes one frame, the <b>Run</b> button processes frames continuously. In <i>run</i> mode, the trigger components (those with a <i>T</i> next to their name) say when the next frame shall be processed. If you don't have any trigger component in your setup, add a <i>Timer Trigger</i> component to configure the processing speed.

Finally, the <b>Reset</b> button allows you to reset all components. Most of the time, SwisTrack finds out automatically when the setup must be restarted (especially when you change the configuration of a component), but there are cases where you want to do that explicitly. When you hit the <b>Reset</b> button, all components are adviced to completely reset their internal state and reload the configuration. This zeroes the frame counter and deletes the track history, for example.

## Running an Experiment

Once your setup is properly configured and working, you probably want to use it for your experiments. This is where the <b>Productive</b> button enters the game.

Before you start your experiment, activate the <b>Productive</b> button. This resets all components and starts them in productive mode. At the end of your experiment, simply hit the <b>Productive</b> button again to release it and switch back to testing mode.

Productive mode has two main differences as compared to testing mode:
* In productive mode, SwisTrack <i>never resets the components automatically</i>. Therefore, only a subset of the configuration parameters are available any more, namely those which do not change the processing completely. For example, you can still adjust the exposure time of a camera, but you cannot change from color to grayscale mode. In addition, it is not possible to add, remove or reorder components in productive mode.
* Output components only write data to the file during productive mode. Hence, your the files contain the data of your experiments only. (Some other components also make slight differences between testing and productive mode. Refer to the [[SwisTrack/ComponentList|component documentation]] for details.)

# The Display

One of the powerful features of SwisTrack is its real-time display, which allows you to watch the output of every component. Some components even allow you to check out input images or intermediate processing steps.

When you click on a component, the display in the main window automatically switches to the output of the selected component. However, you can at any time switch to another display by clicking on the yellow title. Most components provide one display (the output), but some even provide several different displays. (Very few components actually don't provide any display. This is the case for cameras that just receive a stream of data which first has to be translated into a real image, for example.)

If your image is too big to be displayed on the screen, you can drag it with the mouse to inspect the hidden parts. You can also zoom out by clicking with the right mouse button on the image and selecting the appropriate zoom level.

## Working with Multiple Displays

Sometimes, it is handy to see several processing steps at the same time. To do that, choose <b>New Display</b> from the <b>View</b> menu. The window that appears has the same functionality as the main display, but doesn't change the display when you click on a component.

## Saving Displayed Images

A right-click on a display provides you two possibilities for storing the image:
* <b>Save displayed image as ...</b> stores the image as it is displayed on the screen, i.e. with the chosen zoom level. The image is stored as a color image, no matter what type the original image was. All drawings (particles, tracks, text, ...) are retained.
* <b>Save original image as ...</b> stores the image as it was provided by the component, in the format provided by the component. Note that tracks and particles will not appear on that image.

## Status Information

The black bar below the display indicates status information, such as the frame number of the size, about the displayed image.

As a side note, the displayed image is not always the last processed image. The status information shown here belong to the displayed image.

## Display Speed Considerations

Displaying an image on the screen requires some processing and therefore steals some CPU time. If you want to get the maximum performance out of your system, and don't need any display, then choose <i>No display (maximum speed)</i> from the list.

Displaying an image on the screen is done in two steps:
- The component makes a copy of the image it wants to show. This time adds to the processing time (step duration) of the component.
- Once the frame is completely processed, this copy is scaled, converted into a screen image and finally rendered on the screen. This usually takes up much more time than simply copying the image, but does not add to the processing time of the component.

Giving exact numbers is impossible here, as this heavily depends on your hardware and scales almost linearly with the number of pixels of the image. In a simple scenario with not a lot of image processing, however, displaying the image accounts for a significant amount of the whole processing time.

# Timeline

At at the bottom of the main window, SwisTrack displays a timeline with an evolution of its state (running, not running, productive mode, normal mode) and the frame processing steps. This not only allows you to see at a glance what Swistrack is doing, but also to find out where your CPU power is burnt.

By default, SwisTrack records all important events for approximately one second, and displays them afterwards. Hence, what you see in the timeline corresponds to what SwisTrack was doing <i>one second ago</i>.

## Elements on the Timeline

The following elements are drawn on the timeline:
* The ruler in the background indicates the milliseconds (ms) from the time recording of that particular timeline has started.
* While SwisTrack is running (<i>Run</i> button pressed), the otherwise white background changes to light gray.
* The lower third of the bar indicates whether SwisTrack is in testing mode (gray) or productive mode (green).
* The blue boxes in the middle represent the steps. Each box corresponds to the processing time of one component. The box of the selected component is highlighted in red. 
* Black vertical lines indicate leap times, but only few components set leap times.

## Changing View and Update Rate

The context menu that appear if you right-click on the timeline allows you zoom in and out. This is useful to check out the timings more precisely. You can also drag the timeline left and right with your mouse pointer.

The same context menu also allows you to choose between three update rates: 10 seconds, 1 second (default) and manual update. The 10 second update rate is useful when working with low trigger frequencies. The manual update option allows you to define start and end of an acquisition by double-clicking (anywhere) on the timeline. Double-clicking actually stops the acquisition to displays the acquired events, and starts a new acquisition at the same time.

Note that SwisTrack only records the first 1000 events per acquisition. Hence, when using long slow update rates, SwisTrack may display a "Timeline memory exhausted." message in the timeline.

## Saving the Timeline

To save the timeline, right-click on the timeline and choose "Save timeline as ...". The timeline is stored as a text file, with one event per line. Each event contains the following information, separated by tabs:
- Time (seconds from acquisition start, double precision)
- Type of event (string)
- Component name (string), if the event is associated with a component

## Speed Considerations

Recording events has a very low CPU overhead and therefore cannot be switched off. If you want to switch off drawing the timeline, simply switch to manual update mode.