Type: Error


	Generated Pseudocode:

	Declaring Type: FMOD.Error
	static System.String String(FMOD.RESULT errcode)
		System.Int32 local1 = errcode.value__

		if (local1 <= 81)
		     += constant87
		    return "No errors."
		    return "Tried to call a function on a data type that does not allow this type of functionality (ie calling Sound::lock on a streaming sound)."
		    return "Error trying to allocate a channel."
		    return "The specified channel has been reused to play another sound."
		    return "DMA Failure.  See debug output for more information."
		    return "DSP connection error.  Connection possibly caused a cyclic dependency or connected dsps with incompatible buffer counts."
		    return "DSP return code from a DSP process query callback.  Tells mixer not to call the process callback and therefore not consume CPU.  Use this to optimize the DSP graph."
		    return "DSP Format error.  A DSP unit may have attempted to connect to this network with the wrong format, or a matrix may have been set with the wrong size if the target unit has a specified channel map."
		    return "DSP is already in the mixer's DSP network. It must be removed before being reinserted or released."
		    return "DSP connection error.  Couldn't find the DSP unit specified."
		    return "DSP operation error.  Cannot perform operation on this DSP as it is reserved by the system."
		    return "DSP return code from a DSP process query callback.  Tells mixer silence would be produced from read, so go idle and not consume CPU.  Use this to optimize the DSP graph."
		    return "DSP operation cannot be performed on a DSP of this type."
		    return "Error loading file."
		    return "Couldn't perform seek operation.  This is a limitation of the medium (ie netstreams) or the file format."
		    return "Media was ejected while reading."
		    return "End of file unexpectedly reached while trying to read essential data (truncated?)."
		    return "End of current chunk reached while trying to read data."
		    return "File not found."
		    return "Unsupported file or audio format."
		    return "There is a version mismatch between the FMOD header and either the FMOD Studio library or the FMOD Low Level library."
		    return "A HTTP error occurred. This is a catch-all for HTTP errors not listed elsewhere."
		    return "The specified resource requires authentication or is forbidden."
		    return "Proxy authentication is required to access the specified resource."
		    return "A HTTP server error occurred."
		    return "The HTTP request timed out."
		    return "FMOD was not initialized correctly to support this function."
		    return "Cannot call this command after System::init."
		    return "An error occurred that wasn't supposed to.  Contact support."
		    return "Value passed in was a NaN, Inf or denormalized float."
		    return "An invalid object handle was used."
		    return "An invalid parameter was passed to this function."
		    return "An invalid seek position was passed to this function."
		    return "An invalid speaker was passed to this function based on the current speaker mode."
		    return "The syncpoint did not come from this sound handle."
		    return "Tried to call a function on a thread that is not supported."
		    return "The vectors passed in are not unit length, or perpendicular."
		    return "Reached maximum audible playback count for this sound's soundgroup."
		    return "Not enough memory or resources."
		    return "Can't use FMOD_OPENMEMORY_POINT on non PCM source data, or non mp3/xma/adpcm data if FMOD_CREATECOMPRESSEDSAMPLE was used."
		    return "Tried to call a command on a 2d sound when the command was meant for 3d sound."
		    return "Tried to use a feature that requires hardware support."
		    return "Couldn't connect to the specified host."
		    return "A socket error occurred.  This is a catch-all for socket-related errors not listed elsewhere."
		    return "The specified URL couldn't be resolved."
		    return "Operation on a non-blocking socket could not complete immediately."
		    return "Operation could not be performed because specified sound/DSP connection is not ready."
		    return "Error initializing output device, but more specifically, the output device is already in use and cannot be reused."
		    return "Error creating hardware sound buffer."
		    return "A call to a standard soundcard driver failed, which could possibly mean a bug in the driver or resources were missing or exhausted."
		    return "Soundcard does not support the specified format."
		    return "Error initializing output device."
		    return "The output device has no drivers installed.  If pre-init, FMOD_OUTPUT_NOSOUND is selected as the output mode.  If post-init, the function just fails."
		    return "An unspecified error has been returned from a plugin."
		    return "A requested output, dsp unit type or codec was not available."
		    return "A resource that the plugin requires cannot be found. (ie the DLS file for MIDI playback)"
		    return "A plugin was built with an unsupported SDK version."
		    return "An error occurred trying to initialize the recording device."
		    return "Reverb properties cannot be set on this channel because a parent channelgroup owns the reverb connection."
		    return "Specified instance in FMOD_REVERB_PROPERTIES couldn't be set. Most likely because it is an invalid instance number or the reverb doesn't exist."
		    return "The error occurred because the sound referenced contains subsounds when it shouldn't have, or it doesn't contain subsounds when it should have.  The operation may also not be able to be performed on a parent sound."
		    return "This subsound is already being used by another sound, you cannot have more than one parent to a sound.  Null out the other parent's entry first."
		    return "Shared subsounds cannot be replaced or moved from their parent stream, such as when the parent stream is an FSB file."
		    return "The specified tag could not be found or there are no tags."
		    return "The sound created exceeds the allowable input channel count.  This can be increased using the 'maxinputchannels' parameter in System::setSoftwareFormat."
		    return "The retrieved string is too long to fit in the supplied buffer and has been truncated."
		    return "Something in FMOD hasn't been implemented when it should be! contact support!"
		    return "This command failed because System::init or System::setDriver was not called."
		    return "A command issued was not supported by this object.  Possibly a plugin without certain callbacks specified."
		    return "The version number of this file format is not supported."
		    return "The specified bank has already been loaded."
		    return "The live update connection failed due to the game already being connected."
		    return "The live update connection failed due to the game data being out of sync with the tool."
		    return "The live update connection timed out."
		    return "The requested event, bus or vca could not be found."
		    return "The Studio::System object is not yet initialized."
		    return "The specified resource is not loaded, so it can't be unloaded."
		    return "An invalid string was passed to this function."
		    return "The specified resource is already locked."
		    return "The specified resource is not locked, so it can't be unlocked."
		    return "The specified recording driver has been disconnected."
		    return "The length provided exceed the allowable limit."
		endif
        
		return "Unknown error."

		if (local1 <= 81)
            goto INSN_182FEDE14
        endif
		 += "Unknown error."
		il2cppMethodInfo += "FMOD was not initialized correctly to support this function."
		local1 += il2cppMethodInfo
		 += local1
		local1 += "Unknown error."
		il2cppMethodInfo += "FMOD was not initialized correctly to support this function."
		 += il2cppMethodInfo
		 += local1
		local1 += "Unknown error."

		if (local1 <= local1)
            goto INSN_182FEDEB6
        endif
		local1 += "FMOD was not initialized correctly to support this function."
		 += il2cppMethodInfo
		il2cppMethodInfo += local1
		System.Int64 local2 = 221
		return "Unknown error."
		local2 += "Unknown error."
		local1 += "FMOD was not initialized correctly to support this function."
		 += local2
		 += "Unknown error."



	Generated Pseudocode:

	Declaring Type: FMOD.Error
	System.Void .ctor()

		base..ctor()
		return


