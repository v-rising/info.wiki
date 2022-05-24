Type: UpdateTimeManager


	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void ResetFixedUpdateCount()
		this.fixedUpdateCount = 0
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void AddFixedUpdateCount()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Int32 get_FixedUpdateCount()
		System.Int32 fixedUpdateCount = this.fixedUpdateCount
		return fixedUpdateCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	MagicaCloth.UpdateTimeManager/UpdateMode GetUpdateMode()
		MagicaCloth.UpdateTimeManager/UpdateMode updateMode = this.updateMode
		return updateMode



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void SetUpdateMode(MagicaCloth.UpdateTimeManager/UpdateMode mode)
		this.updateMode = mode
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Int32 get_UpdatePerSecond()
		MagicaCloth.UpdateTimeManager/UpdateCount updatePerSeccond = this.updatePerSeccond
		return updatePerSeccond



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void SetUpdatePerSecond(MagicaCloth.UpdateTimeManager/UpdateCount ucount)
		this.updatePerSeccond = ucount
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Single get_UpdateIntervalTime()
		return constant1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Single get_UpdatePower()
		return constant1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Single get_TimeScale()
		System.Single timeScale = this.timeScale
		return timeScale



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void set_TimeScale(System.Single value)

		System.Single single = UnityEngine.Mathf.Clamp01(value) //(Single value)
		this.timeScale = single
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Single get_DeltaTime()
		ulong local1 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		return deltaTime



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Single get_PhysicsDeltaTime()
		ulong local1 = 0

		System.Single fixedDeltaTime = UnityEngine.Time.fixedDeltaTime
		return fixedDeltaTime



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Single get_AverageDeltaTime()
		ulong local1 = 0

		System.Single smoothDeltaTime = UnityEngine.Time.smoothDeltaTime
		return smoothDeltaTime



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Boolean get_IsUnscaledUpdate()
		MagicaCloth.UpdateTimeManager/UpdateMode updateMode = this.updateMode

		if (updateMode == 0)
		    return True
		endif
        
		System.Boolean local2 = updateMode == 10
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Boolean get_IsDelay()
		System.Boolean local1 = this.updateMode == 10
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Single get_FuturePredictionRate()
		System.Single futurePredictionRate = this.futurePredictionRate
		return futurePredictionRate



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void set_FuturePredictionRate(System.Single value)

		System.Single single = UnityEngine.Mathf.Clamp01(value) //(Single value)
		this.futurePredictionRate = single
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Boolean get_UpdateBoneScale()
		System.Boolean updateBoneScale = this.updateBoneScale
		return updateBoneScale



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void set_UpdateBoneScale(System.Boolean value)
		this.updateBoneScale = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Int32 get_WorkerMaximumCount()
		ulong local1 = 0

		System.Int32 jobWorkerMaximumCount = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobWorkerMaximumCount
		return jobWorkerMaximumCount



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UpdateTimeManager
	System.Void .ctor()
		this.updatePerSeccond = 90
		this.timeScale = 1
		this.futurePredictionRate = 1

		base..ctor()
		return


