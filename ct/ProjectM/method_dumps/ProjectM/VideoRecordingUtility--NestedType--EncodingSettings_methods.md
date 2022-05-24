Type: EncodingSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/EncodingSettings
	System.String ToString()
		ulong local1 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append("{ ") //(String value)

		System.String string = System.String.Concat()

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string) //(String value)
		System.String preMediaFilename = this.PreMediaFilename

		System.String string2 = System.String.Concat("PreMediaFilename", ": ", preMediaFilename, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(string2) //(String value)
		System.String preMediaFilename2 = this.PreMediaFilename

		System.String string3 = System.String.Concat("PostMediaFilename", ": ", preMediaFilename2, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.Append(string3) //(String value)

		System.String string4 = .ToString()

		System.String string5 = System.String.Concat("Width", ": ", string4, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.Append(string5) //(String value)

		System.String string6 = .ToString()

		System.String string7 = System.String.Concat("Height", ": ", string6, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.Append(string7) //(String value)

		System.String string8 = .ToString()

		System.String string9 = System.String.Concat("Framerate", ": ", string8, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.Append(string9) //(String value)

		System.String string10 = .ToString()

		System.String string11 = System.String.Concat("VideoBitrate", ": ", string10, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder9 = stringBuilder.Append(string11) //(String value)

		System.String string12 = .ToString()

		System.String string13 = System.String.Concat("EncodeAudio", ": ", string12, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder10 = stringBuilder.Append(string13) //(String value)

		System.String string14 = .ToString()

		System.String string15 = System.String.Concat("AudioBitrate", ": ", string14, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder11 = stringBuilder.Append(string15) //(String value)

		System.String string16 = .ToString()

		System.String string17 = System.String.Concat("Uncompressed", ": ", string16, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder12 = stringBuilder.Append(string17) //(String value)

		System.String string18 = .ToString()

		System.String string19 = System.String.Concat("FastCompression", ": ", string18, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder13 = stringBuilder.Append(string19) //(String value)

		System.Text.StringBuilder stringBuilder14 = stringBuilder.Append(" }") //(String value)

		System.String string20 = stringBuilder.ToString()
		return string20
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/EncodingSettings
	static ProjectM.VideoRecordingUtility/EncodingSettings FromReplaySettings(ProjectM.ReplaySettings replaySettings)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty("Video") //(String value)

		if (isNullOrEmpty != False)
		    ulong local4 = 0

		    System.String saveFolder = ProjectM.Replays.ReplayUtilities.GetSaveFolder()

		    System.String string = System.IO.Path.Combine(saveFolder, "Video") //(String path1, String path2)
		else
		endif
        
		ulong local8 = 0

		System.DateTime now = System.DateTime.Now

		System.String string2 = System.String.Format("VRisingClip_{0:yyyyMMdd-HHmm}", now) //(String format, Object arg0)

		System.String string3 = System.IO.Path.Combine()

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory()

		if (string2 != 0)
            goto INSN_18186878A
        endif
		ulong local16 = 0

		System.Int32 width = UnityEngine.Screen.width

		INSN_18186878A:

		if ( != 0)
            goto INSN_18186879A
        endif
		ulong local18 = 0

		System.Int32 height = UnityEngine.Screen.height

		INSN_18186879A:
		ulong local20 = 0
		ulong local21 = 0
		replaySettings. = local20
		replaySettings.<Verbose>k__BackingField = local21
		replaySettings.Path = local20
		return replaySettings
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VideoRecordingUtility/EncodingSettings
	static System.Void <ToString>g__AppendField|11_0(System.String key, System.String value, ProjectM.VideoRecordingUtility/EncodingSettings/<>c__DisplayClass11_0& cpp2il__autoParamName__idx_2)

		System.String string = System.String.Concat(key, ": ", value, ", ") //(String str0, String str1, String str2, String str3)

		System.Text.StringBuilder stringBuilder = .Append(string) //(String value)
		return
		throw new System.NullReferenceException()


