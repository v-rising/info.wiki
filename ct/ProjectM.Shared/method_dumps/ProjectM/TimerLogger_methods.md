Type: TimerLogger


	Generated Pseudocode:

	Declaring Type: ProjectM.TimerLogger
	static ProjectM.TimerLogger Timer(System.String timerName)
		ulong local1 = 0
		timerName. = local1
		timerName. = local1
		ulong local2 = 0

		System.DateTime utcNow = System.DateTime.UtcNow
		timerName. = utcNow
		return timerName



	Generated Pseudocode:

	Declaring Type: ProjectM.TimerLogger
	System.Void .ctor(System.String timerName)
		this._TimerName = timerName
		ulong local2 = 0

		System.DateTime utcNow = System.DateTime.UtcNow
		this._CreatedAt = utcNow
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TimerLogger
	System.Void System.IDisposable.Dispose()
		System.String _TimerName = this._TimerName

		if (_TimerName != 0)
		    ulong local4 = 0

		    System.DateTime utcNow = System.DateTime.UtcNow

		    System.TimeSpan timeSpan = System.DateTime.op_Subtraction()

		    System.Double totalMilliseconds = .TotalMilliseconds

		    System.String string = .ToString("N2") //(String format)

		    System.String string2 = System.String.Concat(_TimerName, ": ", string, " ms") //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.Log(string2) //(Object message)
		endif
        
		return


