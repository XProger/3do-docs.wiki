# Juggler
## Classes
* [CollectionClass](CollectionClass) Multiple parallel sequences and collections.
* [JuggleeClass](JuggleeClass) Root Juggler class.
* [SequenceClass](SequenceClass) A single sequence of events.

## Function Calls
* [AbortObject](AbortObject) Abnormally stops a Juggler object.
* [AllocObject](AllocObject) Allocates memory for an object.
* [BumpJuggler](BumpJuggler) Bumps the Juggler data-structure index.
* [CreateObject](CreateObject) Creates an object of the given class.
* [DefineClass](DefineClass) Defines a class of objects.
* [DestroyObject](DestroyObject) Destroys an object.
* [FreeObject](FreeObject) Frees memory allocated for an object.
* [GetNthFromObject](GetNthFromObject) Gets the nth element of a collection.
* [GetObjectInfo](GetObjectInfo) Gets the current settings of an object.
* [InitJuggler](InitJuggler) Initializes the Juggler mechanism for controlling events.
* [PrintObject](PrintObject) Prints debugging information about an object.
* [RemoveNthFromObject](RemoveNthFromObject) Removes the nth element of a collection.
* [SetObjectInfo](SetObjectInfo) Sets values in the object based on tag arguments.
* [StartObject](StartObject) Starts an object so the Juggler will play it.
* [StopObject](StopObject) Stops an object so the Juggler won't play it.
* [TermJuggler](TermJuggler) Terminates the Juggler mechanism for controlling events.
* [ValidateObject](ValidateObject) Validates an object.

# Score Playing
* [ChangeScoreControl](ChangeScoreControl) Changes a MIDI control value for a channel.
* [ChangeScorePitchBend](ChangeScorePitchBend) Changes a channel's pitch bend value.
* [ChangeScoreProgram](ChangeScoreProgram) Changes the MIDI program for a channel.
* [ConvertPitchBend](ConvertPitchBend) Converts a MIDI pitch bend value into frequency multiplier.
* [CreateScoreContext](CreateScoreContext) Allocates a score context.
* [DeleteScoreContext](DeleteScoreContext) Deletes a score context.
* [DisableScoreMessages](DisableScoreMessages) Enable or disable printed messages during score playback.
* [FreeChannelInstruments](FreeChannelInstruments) Frees all of a MIDI channel's instruments.
* [GetScoreBendRange](GetScoreBendRange) Gets the current pitch bend range value for a score context.
* [InitScoreDynamics](InitScoreDynamics) Sets up dynamic voice allocation.
* [InitScoreMixer](InitScoreMixer) Creates and initializes a mixer instrument for MIDI score playback.
* [InterpretMIDIEvent](InterpretMIDIEvent) Interprets MIDI events within a MIDI object.
* [InterpretMIDIMessage](InterpretMIDIMessage) Executes a MIDI message.
* [LoadPIMap](LoadPIMap) Loads a program-instrument map from a text file.
* [MFDefineCollection](MFDefineCollection) Creates a Juggler collection from a MIDI file image in RAM.
* [MFLoadCollection](MFLoadCollection) Loads a set of sequences from a MIDI file.
* [MFLoadSequence](MFLoadSequence) Loads a sequence from a MIDI file.
* [MFUnloadCollection](MFUnloadCollection) Unloads a MIDI collection.
* [NoteOffIns](NoteOffIns) Turns off a note played by an instrument.
* [NoteOnIns](NoteOnIns) Turns on a note for an instrument.
* [PurgeScoreInstrument](PurgeScoreInstrument) Purges an unused instrument from a ScoreContext.
* [ReleaseScoreNote](ReleaseScoreNote) Releases a MIDI note, uses voice allocation.
* [SelectSamplePlayer](SelectSamplePlayer) Gets the name of the instrument to play the sample.
* [SetPIMapEntry](SetPIMapEntry) Specifies the instrument to use when a MIDI program change occurs.
* [SetScoreBendRange](SetScoreBendRange) Sets the current pitch bend range value for a score context.
* [StartScoreNote](StartScoreNote) Starts a MIDI note, uses voice allocation.
* [StopScoreNote](StopScoreNote) Stop a MIDI note w/o releasing it, uses voice allocation.
* [TermScoreMixer](TermScoreMixer) Dispose of mixer created by [InitScoreMixer()](InitScoreMixer).
* [UnloadPIMap](UnloadPIMap) Unloads instrument templates loaded previously with PIMapfile.

# Sound Files
* [CloseSoundFile](CloseSoundFile) Closes a SoundFilePlayer data structure and unloads a sound file.
* [CreateSoundFilePlayer](CreateSoundFilePlayer) Creates a SoundFilePlayer data structure to play sound files.
* [DeleteSoundFilePlayer](DeleteSoundFilePlayer) Deletes a SoundFilePlayer data structure.
* [LoadSoundFile](LoadSoundFile) Preloads the first part of a sound file.
* [OpenSoundFile](OpenSoundFile) Creates a SoundFilePlayer data structure and loads a sound file.
* [ReadSoundFile](ReadSoundFile) Reads a sound file.
* [RewindSoundFile](RewindSoundFile) Rewinds a sound file player.
* [ServiceSoundFile](ServiceSoundFile) Spools a sound file from disk to a sound buffer.
* [StartSoundFile](StartSoundFile) Begins playing a sound file.
* [StopSoundFile](StopSoundFile) Stops playing a sound file.
* [UnloadSoundFile](UnloadSoundFile) Unloads a sound file.

# Sound Player
* [spAddMarker](spAddMarker) Add a new SPMarker to an SPSound.
* [spAddSample](spAddSample) Create an SPSound for a Sample Item.
* [spAddSoundFile](spAddSoundFile) Create an SPSound for an AIFF sound file.
* [spBranchAtMarker](spBranchAtMarker) Set up a static branch at a marker.
* [spClearDefaultDecisionFunction](spClearDefaultDecisionFunction) Clears global decision function.
* [spClearMarkerDecisionFunction](spClearMarkerDecisionFunction) Clears a marker decision function.
* [spContinueAtMarker](spContinueAtMarker) Clear static branch at a marker.
* [spCreatePlayer](spCreatePlayer) Create an SPPlayer.
* [SPDecisionFunction](SPDecisionFunction) Typedef for decision callback functions
* [spDeletePlayer](spDeletePlayer) Delete an SPPlayer.
* [spDumpPlayer](spDumpPlayer) Print debug information for sound player
* [spFindMarkerName](spFindMarkerName) Return pointer an SPMarker by looking up its name.
* [spGetMarkerName](spGetMarkerName) Get name of an SPMarker.
* [spGetMarkerPosition](spGetMarkerPosition) Get position of an SPMarker.
* [spGetPlayerFromSound](spGetPlayerFromSound) Get SPPlayer that owns an SPSound.
* [spGetPlayerSignalMask](spGetPlayerSignalMask) Get set of signals player will send to client.
* [spGetPlayerStatus](spGetPlayerStatus) Get current status of an SPPlayer.
* [spGetSoundFromMarker](spGetSoundFromMarker) Get SPSound that owns an SPMarker.
* [spIsSoundInUse](spIsSoundInUse) Determines if SPPlayer is currently reading from a particular SPSound.
* [spLinkSounds](spLinkSounds) Branch at end of one sound to beginning of another.
* [spLoopSound](spLoopSound) Branch at end of sound back to the beginning.
* [spPause](spPause) Pause an SPPlayer.
* [spRemoveMarker](spRemoveMarker) Manually remove an SPMarker from an SPSound.
* [spRemoveSound](spRemoveSound) Manually remove an SPSound from an SPPlayer.
* [spResume](spResume) Resume playback of an SPPlayer after being paused.
* [spService](spService) Service SPPlayer
* [spSetBranchAction](spSetBranchAction) Set up an SPAction to branch to the specified marker.
* [spSetDefaultDecisionFunction](spSetDefaultDecisionFunction) Install a global decision function to be called for every marker.
* [spSetMarkerDecisionFunction](spSetMarkerDecisionFunction) Install a marker decision function.
* [spSetStopAction](spSetStopAction) Set up an SPAction to stop reading.
* [spStartPlaying](spStartPlaying) Begin emitting sound for an SPPlayer.
* [spStartReading](spStartReading) Start SPPlayer reading from an SPSound.
* [spStop](spStop) Stops an SPPlayer
* [spStopAtMarker](spStopAtMarker) Stop when playback reaches marker.

# Sound Spooler
* [SoundBufferFunc](SoundBufferFunc) SoundSpooler callback function typedef.
* [ssplAbort](ssplAbort) Abort SoundSpooler buffers in active queue.
* [ssplAttachInstrument](ssplAttachInstrument) Attach new sample player instrument to SoundSpooler.
* [ssplCreateSoundSpooler](ssplCreateSoundSpooler) Create a SoundSpooler.
* [ssplDeleteSoundSpooler](ssplDeleteSoundSpooler) Delete a SoundSpooler.
* [ssplDetachInstrument](ssplDetachInstrument) Delete a SoundSpooler.
* [ssplDumpSoundBufferNode](ssplDumpSoundBufferNode) Print debug info for SoundBufferNode.
* [ssplDumpSoundSpooler](ssplDumpSoundSpooler) Print debug info for SoundSpooler.
* [ssplGetSBMsgClass](ssplGetSBMsgClass) Get class of message passed to SoundBufferFunc.
* [ssplGetSequenceNum](ssplGetSequenceNum) Get Sequence Number of a SoundBufferNode.
* [ssplGetSpoolerStatus](ssplGetSpoolerStatus) Get SoundSpooler status flags.
* [ssplGetUserData](ssplGetUserData) Get User Data from a SoundBufferNode.
* [ssplIsSpoolerActive](ssplIsSpoolerActive) Test if spooler has anything in its active queue.
* [ssplPause](ssplPause) Pauses the SoundSpooler
* [ssplPlayData](ssplPlayData) Waits for next available buffer then sends a block full of data to the spooler. (convenience routine).
* [ssplProcessSignals](ssplProcessSignals) Process completion signals that have been received.
* [ssplRequestBuffer](ssplRequestBuffer) Asks for an available buffer.
* [ssplReset](ssplReset) Reset Sound Spooler.
* [ssplResume](ssplResume) Resume SoundSpooler playback.
* [ssplSendBuffer](ssplSendBuffer) Send a buffer full of data.
* [ssplSetBufferAddressLength](ssplSetBufferAddressLength) Attach sample data to a SoundBufferNode.
* [ssplSetSoundBufferFunc](ssplSetSoundBufferFunc) Install new SoundBufferFunc in SoundSpooler.
* [ssplSetUserData](ssplSetUserData) Store user data in a SoundBufferNode.
* [ssplSpoolData](ssplSpoolData) Send a block full of data. (convenience routine)
* [ssplStartSpooler](ssplStartSpooler) Start SoundSpooler.
* [ssplStartSpoolerTags](ssplStartSpoolerTags) Start SoundSpooler with tags.
* [ssplStopSpooler](ssplStopSpooler) Stop SoundSpooler.
* [ssplUnrequestBuffer](ssplUnrequestBuffer) Return an unused buffer to the sound spooler.
* [UserBufferProcessor](UserBufferProcessor) Callback function called by [ssplProcessSignals()](ssplProcessSignals), [ssplAbort()](ssplAbort) and [ssplReset()](ssplReset).

