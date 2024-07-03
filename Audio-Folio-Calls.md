* [AbandonInstrument](AbandonInstrument) Make an instrument available for adoption.
* [AbortTimerCue](AbortTimerCue) Cancels a timer request enqueued with [SignalAtTime()](SignalAtTime).
* [AdoptInstrument](AdoptInstrument) Adopt an abandoned instrument.
* [AllocAmplitude](AllocAmplitude) Allocates amplitude from available system amplitude.
* [AllocInstrument](AllocInstrument) Allocates an instrument using a template.
* [AttachEnvelope](AttachEnvelope) Attaches an envelope to an instrument and creates an attachment item.
* [AttachSample](AttachSample) Connects sample to instrument's FIFO.
* [AudioTimeLaterThan](AudioTimeLaterThan) Compare two AudioTime values with wraparound.
* [AudioTimeLaterThanOrEqual](AudioTimeLaterThanOrEqual) Compare two AudioTime values with wraparound.
* [BendInstrumentPitch](BendInstrumentPitch) Bends an instrument's output pitch up or down by a specified amount.
* [CloseAudioFolio](CloseAudioFolio) Closes the Audio folio.
* [CompareAudioTimes](CompareAudioTimes) Compare two AudioTime values with wraparound.
* [ConnectInstruments](ConnectInstruments) Patches the output of an instrument to the input of another instrument.
* [Convert12TET_F16](Convert12TET_F16) Converts a pitch bend value in semitones and cents into an f16 bend value.
* [CreateCue](CreateCue) Creates an audio cue.
* [CreateDelayLine](CreateDelayLine) Creates a delay for echoes and reverberations.
* [CreateEnvelope](CreateEnvelope) Creates an envelope for a sample or cue.
* [CreateInsTemplate](CreateInsTemplate) Generic template creation function.
* [CreateInstrument](CreateInstrument) Creates an instrument using a template.
* [CreateProbe](CreateProbe) Connects a task to an instrument controller.
* [CreateSample](CreateSample) Generic sample creation function.
* [CreateTuning](CreateTuning) Creates a tuning item.
* [DebugSample](DebugSample) Prints sample information for debugging.
* [DefineInsTemplate](DefineInsTemplate) Creates an instrument template from a .dsp file.
* [DefineSampleHere](DefineSampleHere) Defines a sample from a data stream.
* [DeleteCue](DeleteCue) Deletes an audio cue created by [CreateCue()](CreateCue).
* [DeleteDelayLine](DeleteDelayLine) Deletes a delay line.
* [DeleteEnvelope](DeleteEnvelope) Deletes an envelope created by [CreateEnvelope()](CreateEnvelope).
* [DeleteInstrument](DeleteInstrument) Frees an instrument and its resources allocated by [CreateInstrument()](CreateInstrument).
* [DeleteProbe](DeleteProbe) Releases a task from a probe it has grabbed.
* [DeleteTuning](DeleteTuning) Deletes a tuning.
* [DetachEnvelope](DetachEnvelope) Detaches an envelope from an instrument.
* [DetachSample](DetachSample) Disconnects sample from instrument.
* [DisconnectInstruments](DisconnectInstruments) Disconnects one instrument from another.
* [DisownAudioClock](DisownAudioClock) Gives up ownership of the audio clock.
* [EnableAudioInput](EnableAudioInput) Enable Anvil audio input.
* [FreeAmplitude](FreeAmplitude) Inverse of [AllocAmplitude()](AllocAmplitude).
* [FreeInstrument](FreeInstrument) Frees an instrument and its resources allocated by [AllocInstrument()](AllocInstrument).
* [GetAudioCyclesUsed](GetAudioCyclesUsed) Poll current number of DSP cycles.
* [GetAudioDuration](GetAudioDuration) Asks for the current duration of an audio clock tick.
* [GetAudioFolioInfo](GetAudioFolioInfo) Get system-wide audio settings.
* [GetAudioFrameCount](GetAudioFrameCount) Gets count of frames executed.
* [GetAudioItemInfo](GetAudioItemInfo) Gets information about an audio item.
* [GetAudioRate](GetAudioRate) Asks for current audio clock rate.
* [GetAudioTime](GetAudioTime) Queries current audio time.
* [GetCueSignal](GetCueSignal) Returns a signal mask for a cue.
* [GetKnobName](GetKnobName) Queries name of one of an Instrument's knob.
* [GetNumKnobs](GetNumKnobs) Finds how many knobs an Instrument has.
* [GrabKnob](GrabKnob) Gain direct access to one of an Instrument's knobs.
* [LinkAttachments](LinkAttachments) Connects sample attachments for sequential playback.
* [LoadInsTemplate](LoadInsTemplate) Loads template for creating instruments.
* [LoadInstrument](LoadInstrument) Loads Instrument and Template in one call.
* [LoadSample](LoadSample) Loads an AIFF or AIFC sample from file.
* [LoadSampleHere](LoadSampleHere) Loads an AIFC sample from file into RAM allocated and freed by a custom function.
* [MakeSample](MakeSample) Makes a sample from memory (OBSOLETE)
* [MonitorAttachment](MonitorAttachment) Monitors an attachment, sends a cue at a specified point.
* [OpenAudioFolio](OpenAudioFolio) Opens the Audio folio.
* [OwnAudioClock](OwnAudioClock) Takes ownership of audio clock.
* [PauseInstrument](PauseInstrument) Pauses an instrument's playback.
* [ReadProbe](ReadProbe) Read the value of a Probe.
* [ReleaseAttachment](ReleaseAttachment) Releases an attachment.
* [ReleaseInstrument](ReleaseInstrument) Instruct an instrument to begin to finish (Note Off).
* [ReleaseKnob](ReleaseKnob) Releases a knob grabbed with [GrabKnob()](GrabKnob).
* [ResumeInstrument](ResumeInstrument) Resumes playback of a paused instrument.
* [ScanSample](ScanSample) Loads a truncated sample file.
* [SetAudioDuration](SetAudioDuration) Changes duration of audio clock tick.
* [SetAudioItemInfo](SetAudioItemInfo) Sets parameters of an audio item.
* [SignalAtTime](SignalAtTime) Requests a wake-up call at a given time.
* [SleepAudioTicks](SleepAudioTicks) Enters wait state for a number of audio ticks (OBSOLETE)
* [SleepUntilTime](SleepUntilTime) Enters wait state until a specified audio time.
* [StartAttachment](StartAttachment) Starts an attachment.
* [StartInstrument](StartInstrument) Begins playing an instrument (Note On).
* [StopAttachment](StopAttachment) Stops an attachment.
* [StopInstrument](StopInstrument) Abruptly stops an instrument.
* [TraceAudio](TraceAudio) Turns specific audio diagnostics on or off (OBSOLETE)
* [TuneInsTemplate](TuneInsTemplate) Applies the specified tuning to an instrument template.
* [TuneInstrument](TuneInstrument) Applies the specified tuning to an instrument.
* [TweakKnob](TweakKnob) Changes the value of a knob.
* [TweakRawKnob](TweakRawKnob) Changes the value of a knob using a raw value.
* [UnloadInsTemplate](UnloadInsTemplate) Unloads an instrument template.
* [UnloadInstrument](UnloadInstrument) Unloads an instrument loaded with [LoadInstrument()](LoadInstrument).
* [UnloadSample](UnloadSample) Deletes a sample and frees its resources.
* [WhereAttachment](WhereAttachment) Returns the current playing location attachment.
