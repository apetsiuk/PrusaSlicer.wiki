To run the ITC algorithm from the GUI, the following changes need to be made:

- In Solution Explorer: **libslic3r_gui/BackgroundSlicingProcess.cpp**
- In source folder: **src/slic3r/GUI/BackgroundSlicingProcess.cpp**

[GUI/BackgroundSlicingProcess.cpp](https://github.com/prusa3d/PrusaSlicer/blob/e0f7263a4c8d3574ff9ab09b08363be55ef17da3/src/slic3r/GUI/BackgroundSlicingProcess.cpp#L147), commit: [```7705f61```](https://github.com/apetsiuk/PrusaSlicer/commit/7705f6183c9ef65ad6b85f057e5a298cba6e1c29)

**Original:**

![image](https://github.com/apetsiuk/PrusaSlicer/assets/35607411/c2dfb8b3-6484-4f77-83e1-7daa3cbcba55)

**Modified:**

```cpp
// This function may one day be merged into the Print, but historically the print was separated
// from the G-code generator.
void BackgroundSlicingProcess::process_fff()
{
	assert(m_print == m_fff_print);
    m_print->process();
	wxCommandEvent evt(m_event_slicing_completed_id);
	// Post the Slicing Finished message for the G-code viewer to update.
	// Passing the timestamp 
	evt.SetInt((int)(m_fff_print->step_state_with_timestamp(PrintStep::psSlicingFinished).timestamp));
	wxQueueEvent(GUI::wxGetApp().mainframe->m_plater, evt.Clone());

	
	if(m_print->full_print_config().option<ConfigOptionBool>("atc_enable_tool_clustering")->value == true) // itc layer batching
		m_fff_print->export_batched_gcode(m_temp_output_path, m_gcode_result, [this](const ThumbnailsParams& params) { return this->render_thumbnails(params); }); // atc layer batching
	else // regular slicing
		m_fff_print->export_gcode(m_temp_output_path, m_gcode_result, [this](const ThumbnailsParams& params) { return this->render_thumbnails(params); }); // regular slicing
...

```


