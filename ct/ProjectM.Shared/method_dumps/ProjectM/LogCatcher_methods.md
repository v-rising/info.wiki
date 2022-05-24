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
                goto INSN_182592C6A
            endif
		endif
        
		local37[0] = fileNameWithoutExtension

		if ("-" == 0)
            goto INSN_1825929F8
        endif

		if ("-" == 0)
            goto INSN_182592C8A
        endif

		INSN_1825929F8:
		local37[1] = "-"

		if ("custom" == 0)
            goto INSN_182592A2E
        endif

		if ("-" == 0)
            goto INSN_182592CAA
        endif

		INSN_182592A2E:
		local37[2] = "custom"

		if ("-prev" == 0)
            goto INSN_182592A72
        endif

		if ("-prev" == 0)
            goto INSN_182592CCA
        endif

		INSN_182592A72:
		local37[3] = "-prev"

		if (extension == 0)
            goto INSN_182592AA8
        endif

		if ("-prev" == 0)
            goto INSN_182592CEA
        endif

		INSN_182592AA8:
		local37[4] = extension

		System.String string3 = System.String.Concat(local37) //(String[] values)

		System.String string4 = System.IO.Path.Combine(directoryName, string3) //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string2) //(String path)

		if (boolean == False)
            goto INSN_182592B30
        endif

		System.Boolean boolean2 = System.IO.File.Exists(string4) //(String path)

		if (boolean2 == False)
            goto INSN_182592B0A
        endif

		System.IO.File.Delete(string4) //(String path)

		INSN_182592B0A:

		System.IO.File.Move(string2, string4) //(String sourceFileName, String destFileName)

		INSN_182592B30:

		System.IO.StreamWriter streamWriter = System.IO.File.CreateText(string2) //(String path)
		 += 40
		ProjectM.LogCatcher._ServerStarted = streamWriter

		UnityEngine.Debug.LogError("Unable to open Log file for writing!") //(Object message)

		UnityEngine.Debug.LogException()

		if (local3 == 0)
            goto INSN_182592C3F
        endif

		UnityEngine.Debug.LogError("Unable to rename/move pervious Log file!") //(Object message)

		UnityEngine.Debug.LogException(local3) //(Exception exception)

		INSN_182592C3F:

		if (local3 != 0)
            goto INSN_182592D0A
        endif
		return

		INSN_182592C6A:

		INSN_182592C8A:

		INSN_182592CAA:

		INSN_182592CCA:

		INSN_182592CEA:

		INSN_182592D0A:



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
		ulong local5 = 0

		if (local4 != 0)

		    if (local4 != 0)

		        if (local4 != 0)

		            if (local4 != 0)

		                if (local4 == 1)
		                else
		                else
		                else
		                else
		                endif
                        
		                 += 8
		                ProjectM.LogCatcher._ServerStarted = logLine
		            endif
                    
		        endif
                
		        ProjectM.LogCatcher/Options _Options = ProjectM.LogCatcher._Options
		        System.String _PrevLogLine = ProjectM.LogCatcher._PrevLogLine

		        System.Boolean boolean = _PrevLogLine.Equals(logLine) //(String value)

		        if (boolean == False)
                    goto INSN_182593051
                endif

		        INSN_182593051:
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
                    goto INSN_182593313
                endif
		        System.IO.StreamWriter _LogFile4 = ProjectM.LogCatcher._LogFile

		        _LogFile4.WriteLine(stackTrace) //(String value)

		        INSN_182593313:
		        System.IO.StreamWriter _LogFile5 = ProjectM.LogCatcher._LogFile

		        _LogFile5.Flush()

		        System.Int32 hour2 = .Hour
		        ProjectM.LogCatcher._PrevHour = hour2

		        if ( <= 0)
                    goto INSN_18259343F
                endif
		         += 48
		        ProjectM.LogCatcher._ServerStarted = constant196

		        INSN_18259343F:

		        if (local5 != 0)
                    goto INSN_18259347C
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18259347C:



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


