# Video Playback Performance Metrics Overview

## Purpose

This document provides a standardized set of metrics for monitoring and evaluating video playback performance across various platforms. These metrics are designed to measure synchronization between the display and the video pipeline, as well as the effectiveness of frame handling and conversion processes. Accurate tracking of these metrics enables consistent playback quality, performance analysis, and identification of playback issues.

## Core Metrics

1. **VSync Frame Rate**  
   - **Definition**: The frame rate of the display, representing the refresh rate at which frames are displayed.
   - **Use**: Determines the frequency with which the display refreshes, critical for synchronizing video playback.

2. **Number of VSyncs**
   - **Definition**: The total count of vertical synchronization (VSync) events that have occurred during playback.
   - **Use**: Tracks how many times the display has refreshed during a specific playback period.

3. **Number of Displayed Frames**
   - **Definition**: The count of decoded frames that have successfully been displayed on the screen.
   - **Use**: Indicates the number of frames that were processed and shown, which should generally match or relate directly to the number of VSyncs depending on the playback rate.

4. **Number of Frame Rate Conversions (FRC)**
   - **Definition**: Occurs when an encoded frame rate differs from the display’s refresh rate, necessitating frame rate adjustments.
   - **Use**: Measures the proportion of frame rate conversions against the displayed frames. For instance:
      - A 24fps encoded stream shown at 48fps should maintain a 50:50 FRC-to-displayed frames ratio.
      - A 60fps encoded stream displayed at 60fps should have an FRC-to-displayed frames ratio of 0:100.

5. **Number of Repeated Frames**
   - **Definition**: The count of frames repeated due to the next frame’s presentation timestamp (PTS) arriving too early, or when the video is paused.
   - **Use**: Indicates instances of frame repetition, helping to diagnose synchronization issues where frames are displayed more than once due to timing or state management.

6. **Number of Dropped Frames**
   - **Definition**: The count of frames that were discarded because their PTS was behind the system’s presentation clock (STC).
   - **Use**: Reveals instances of frame drops, often caused by performance bottlenecks or lag, impacting playback smoothness.

7. **Number of Underruns**
   - **Definition**: The count of times the video pipeline ran empty, where the display frame queue size reached one frame or lower.
   - **Use**: Indicates pipeline starvation, a condition where the playback pipeline cannot keep up with the display’s demand, causing playback interruptions.

## Expected Metric Behavior During Playback

When analyzing playback performance using these metrics, certain expected behaviors should be considered to ensure optimal performance:

- **VSyncs Consistency**: The number of VSync events should align with the playback duration and VSync frame rate. For example, a test time of 10 seconds with a 60Hz VSync rate should result in 600 VSync events.
  
- **Displayed Frames**: The number of displayed frames should correspond to the encoded frame rate relative to the VSync rate. Depending on the encoded rate, displayed frames could either match the number of VSyncs or be half.

- **Frame Rate Conversions (FRC)**: Ideally, frame rate conversions should match the expected ratios based on the encoded and displayed frame rates. For instance:
   - For a 24fps video displayed at 48fps, FRC should have a 50:50 conversion ratio.
   - For a 60fps video displayed at 60fps, FRC should maintain a 0:100 ratio.

- **Repeated, Dropped Frames, and Underruns**: These values should ideally remain at zero, indicating smooth playback. Non-zero values signal issues that may need attention:
   - **Repeated Frames** may suggest timing issues with frame PTS or pauses.
   - **Dropped Frames** highlight performance or lag issues, where the pipeline fails to keep up with real-time playback.
   - **Underruns** often indicate buffer starvation or pipeline issues.

## Additional Considerations

We need to define a HAL layer to for collecting these metrics to establish a consistent framework for collecting these metrics across different hardware and software platforms.

