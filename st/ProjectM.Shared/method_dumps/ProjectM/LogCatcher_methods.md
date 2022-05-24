Type: LogCatcher


	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static ProjectM.LogCatcher/LogData get_Data()
		ProjectM.LogCatcher/LogData _Data = ProjectM.LogCatcher._Data
		  = .
		il2cppMethodInfo. = _Data
		il2cppMethodInfo. = constant10
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void Initialize(ProjectM.LogCatcher/Options options, System.String customLogName)
		. = 18446744073709551614
		System.Int32 local2 = options.value__
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.LogCatcher._Data = local4
		. = local4
		. = local4
		 += 8
		ProjectM.LogCatcher._ServerStarted = local3
		ProjectM.LogCatcher._ServerStarted = local3
		ProjectM.LogCatcher._ClientStarted = local3
		ulong local6 = 0

		ProjectM.LogCatcher.ResetLog()
		ProjectM.LogCatcher._Options = local2
		System.Action action = new System.Action()
		ulong local9 = 0

		action..ctor(local9, {'OnQuit' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		UnityEngine.Application.add_quitting(action) //(Action value)
		UnityEngine.Application/LogCallback logCallback = new UnityEngine.Application/LogCallback()
		ulong local13 = 0

		logCallback..ctor(local13, {'OnLogMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		UnityEngine.Application.remove_logMessageReceived(logCallback) //(LogCallback value)
		UnityEngine.Application/LogCallback logCallback2 = new UnityEngine.Application/LogCallback()
		ulong local17 = 0

		logCallback2..ctor(local17, {'OnLogMessageReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		UnityEngine.Application.add_logMessageReceived(logCallback2) //(LogCallback value)
		ulong local19 = 0

		System.String consoleLogPath = UnityEngine.Application.consoleLogPath

		System.String directoryName = System.IO.Path.GetDirectoryName(consoleLogPath) //(String path)
		ulong local23 = 0

		System.String consoleLogPath2 = UnityEngine.Application.consoleLogPath

		System.String fileNameWithoutExtension = System.IO.Path.GetFileNameWithoutExtension(consoleLogPath2) //(String path)
		ulong local27 = 0

		System.String consoleLogPath3 = UnityEngine.Application.consoleLogPath

		System.String extension = System.IO.Path.GetExtension(consoleLogPath3) //(String path)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(customLogName) //(String value)
		string  = isNullOrEmpty != False ? "custom" : ""

		System.String string = System.String.Concat(fileNameWithoutExtension, "-", "custom", extension) //(String str0, String str1, String str2, String str3)

		System.String string2 = System.IO.Path.Combine(directoryName, string) //(String path1, String path2)
		System.Int64 local36 = 5
		System.String[] local37 = new System.String[5]

		if (fileNameWithoutExtension != 0)

		    if (local37 == 0)
                goto INSN_180DB8CCA
            endif
		endif
        
		local37[0] = fileNameWithoutExtension

		if ("-" == 0)
            goto INSN_180DB8A58
        endif

		if ("-" == 0)
            goto INSN_180DB8CEA
        endif

		INSN_180DB8A58:
		local37[1] = "-"

		if ("custom" == 0)
            goto INSN_180DB8A8E
        endif

		if ("-" == 0)
            goto INSN_180DB8D0A
        endif

		INSN_180DB8A8E:
		local37[2] = "custom"

		if ("-prev" == 0)
            goto INSN_180DB8AD2
        endif

		if ("-prev" == 0)
            goto INSN_180DB8D2A
        endif

		INSN_180DB8AD2:
		local37[3] = "-prev"

		if (extension == 0)
            goto INSN_180DB8B08
        endif

		if ("-prev" == 0)
            goto INSN_180DB8D4A
        endif

		INSN_180DB8B08:
		local37[4] = extension

		System.String string3 = System.String.Concat(local37) //(String[] values)

		System.String string4 = System.IO.Path.Combine(directoryName, string3) //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string2) //(String path)

		if (boolean == False)
            goto INSN_180DB8B90
        endif

		System.Boolean boolean2 = System.IO.File.Exists(string4) //(String path)

		if (boolean2 == False)
            goto INSN_180DB8B6A
        endif

		System.IO.File.Delete(string4) //(String path)

		INSN_180DB8B6A:

		System.IO.File.Move(string2, string4) //(String sourceFileName, String destFileName)

		INSN_180DB8B90:

		System.IO.StreamWriter streamWriter = System.IO.File.CreateText(string2) //(String path)
		 += 40
		ProjectM.LogCatcher._ServerStarted = streamWriter

		UnityEngine.Debug.LogError("Unable to open Log file for writing!") //(Object message)

		UnityEngine.Debug.LogException()

		if (local3 == 0)
            goto INSN_180DB8C9F
        endif

		UnityEngine.Debug.LogError("Unable to rename/move pervious Log file!") //(Object message)

		UnityEngine.Debug.LogException(local3) //(Exception exception)

		INSN_180DB8C9F:

		if (local3 != 0)
            goto INSN_180DB8D6A
        endif
		return

		INSN_180DB8CCA:

		INSN_180DB8CEA:

		INSN_180DB8D0A:

		INSN_180DB8D2A:

		INSN_180DB8D4A:

		INSN_180DB8D6A:



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void OnQuit()
		ulong local0 = 0

		ProjectM.LogCatcher.ResetLog()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void Reset()
		ulong local0 = 0
		ProjectM.LogCatcher._Data = local0
		. = local0
		. = local0
		 += 8
		. = 0
		ulong local2 = 0

		ProjectM.LogCatcher.ResetLog()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void ResetLog()
		ulong local0 = 0
		 += 48
		ProjectM.LogCatcher._ServerStarted = local0
		ProjectM.LogCatcher._PrevHour = local0
		ProjectM.LogCatcher._RepeatCounter = local0
		System.IO.StreamWriter _LogFile = ProjectM.LogCatcher._LogFile

		_LogFile.Flush()
		System.IO.StreamWriter _LogFile2 = ProjectM.LogCatcher._LogFile

		_LogFile2.Close()
		System.IO.StreamWriter _LogFile3 = ProjectM.LogCatcher._LogFile

		_LogFile3.Dispose()
		 += 40
		ProjectM.LogCatcher._ServerStarted = local0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void OnLogMessageReceived(System.String logLine, System.String stackTrace, UnityEngine.LogType type)
		System.Int32 local4 = type.value__

		if (constant1 == 0)
		endif
        
		ulong local5 = 0

		if (local4 == 0)
            goto INSN_180DB8F2B
        endif

		if (local4 == 0)
            goto INSN_180DB8EFB
        endif

		if (local4 == 0)
            goto INSN_180DB8EC8
        endif

		if (local4 == 0)
            goto INSN_180DB8E95
        endif

		if (local4 != 1)
            goto INSN_180DB8FA7
        endif

		INSN_180DB8E95:

		INSN_180DB8EC8:

		INSN_180DB8EFB:

		INSN_180DB8F2B:
		 += 8
		ProjectM.LogCatcher._ServerStarted = logLine

		INSN_180DB8FA7:
		ProjectM.LogCatcher/Options _Options = ProjectM.LogCatcher._Options
		System.String _PrevLogLine = ProjectM.LogCatcher._PrevLogLine

		System.Boolean boolean = _PrevLogLine.Equals(logLine) //(String value)

		if (boolean == False)
            goto INSN_180DB90B1
        endif

		INSN_180DB90B1:
		ulong local10 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		System.String string = .ToString("HH:mm:ss") //(String format)
		System.IO.StreamWriter _LogFile = ProjectM.LogCatcher._LogFile
		System.Int32 _RepeatCounter = ProjectM.LogCatcher._RepeatCounter

		System.String string2 = System.String.Format("-- [Meta] Repeated: {0}", _RepeatCounter) //(String format, Object arg0)

		_LogFile.WriteLine(string2) //(String value)
		 += 48
		ProjectM.LogCatcher._ServerStarted = local5
		ProjectM.LogCatcher._RepeatCounter = local5

		System.Int32 hour = .Hour
		System.IO.StreamWriter _LogFile2 = ProjectM.LogCatcher._LogFile

		System.String string3 = .ToString("yyyy-MM-dd") //(String format)

		System.String string4 = System.String.Concat("-- [Meta] New Day: ", string3) //(String str0, String str1)

		_LogFile2.WriteLine(string4) //(String value)
		System.IO.StreamWriter _LogFile3 = ProjectM.LogCatcher._LogFile

		System.String string5 = System.String.Format()

		_LogFile3.WriteLine(string5) //(String value)

		[instruction error - managed method being called is null]

		if (constant155 != 0)
            goto INSN_180DB9373
        endif
		System.IO.StreamWriter _LogFile4 = ProjectM.LogCatcher._LogFile

		_LogFile4.WriteLine(stackTrace) //(String value)

		INSN_180DB9373:
		System.IO.StreamWriter _LogFile5 = ProjectM.LogCatcher._LogFile

		_LogFile5.Flush()

		System.Int32 hour2 = .Hour
		ProjectM.LogCatcher._PrevHour = hour2

		if ( <= 0)
            goto INSN_180DB949F
        endif
		 += 48
		ProjectM.LogCatcher._ServerStarted = constant196

		INSN_180DB949F:

		if (local5 != 0)
            goto INSN_180DB94DC
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180DB94DC:



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void ServerStarted()
		ulong local0 = 0

		ProjectM.LogCatcher.Started()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void ClientStarted()
		ulong local0 = 0
		. = 1

		ProjectM.LogCatcher.Started()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void Started()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LogCatcher
	static System.Void .cctor()


