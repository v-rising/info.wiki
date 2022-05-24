Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.DayNightCycle& cycle)

		if (constant4 != 0)
		    Unity.Mathematics.Random randomHelper = this.randomHelper

		    cycle.CalculateNextBloodMoonDay(randomHelper) //(Random random)
		endif
        

		if (this.dayNightCycleDisabled == False)
            goto INSN_1821E0370
        endif

		if (constant7 != 0)
            goto INSN_1821E035D
        endif
		ulong local4 = 0

		ProjectM.DayNightCycleExtensions.UpdateTime(cycle) //(DayNightCycle& cycle)

		INSN_1821E035D:

		INSN_1821E0370:

		ProjectM.DayNightCycleExtensions.SetTime(cycle, local4) //(DayNightCycle& cycle, Double time)
		System.Boolean playerPvPEnabled = this.playerPvPEnabled
		cycle.PlayerPvPEnabled = playerPvPEnabled
		System.Boolean castlePvPEnabled = this.castlePvPEnabled
		cycle.CastlePvPEnabled = castlePvPEnabled
		return



	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(DayNightCycleSystem/<>c__DisplayClass3_0& displayClass)
		this.isServer = constant1
		Unity.Mathematics.Random randomHelper = displayClass.randomHelper
		this.randomHelper = randomHelper
		System.Boolean dayNightCycleDisabled = displayClass.dayNightCycleDisabled
		this.dayNightCycleDisabled = dayNightCycleDisabled
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		System.Boolean playerPvPEnabled = displayClass.playerPvPEnabled
		this.playerPvPEnabled = playerPvPEnabled
		System.Boolean castlePvPEnabled = displayClass.castlePvPEnabled
		this.castlePvPEnabled = castlePvPEnabled
		return



	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(DayNightCycleSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.isServer = constant1
		Unity.Mathematics.Random randomHelper = this.randomHelper
		displayClass.randomHelper = randomHelper
		System.Boolean dayNightCycleDisabled = this.dayNightCycleDisabled
		displayClass.dayNightCycleDisabled = dayNightCycleDisabled
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		System.Boolean playerPvPEnabled = this.playerPvPEnabled
		displayClass.playerPvPEnabled = playerPvPEnabled
		System.Boolean castlePvPEnabled = this.castlePvPEnabled
		displayClass.castlePvPEnabled = castlePvPEnabled
		return



	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.DayNightCycle dayNightCycle = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(DayNightCycleSystem componentSystem, DayNightCycleSystem/<>c__DisplayClass3_0& displayClass)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0/RunWithoutJobSystem_00000010$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<DayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


