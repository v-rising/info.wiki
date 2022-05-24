Type: StopWatch


	Generated Pseudocode:

	Declaring Type: MagicaCloth.StopWatch
	MagicaCloth.StopWatch Start()
		ulong local1 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		this.startTime = realtimeSinceStartup
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StopWatch
	MagicaCloth.StopWatch Stop()
		ulong local1 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		this.endTime = realtimeSinceStartup
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StopWatch
	System.Single get_ElapsedSeconds()
		System.Single endTime = this.endTime
		return endTime



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StopWatch
	System.Single get_ElapsedMilliseconds()
		System.Single endTime = this.endTime
		System.Single local2 = endTime * 1000
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StopWatch
	System.Void .ctor()

		base..ctor()
		return


