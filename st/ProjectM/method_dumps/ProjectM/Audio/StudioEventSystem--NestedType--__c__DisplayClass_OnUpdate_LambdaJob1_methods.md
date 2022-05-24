Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Audio.StudioEventParameterBuffer> parameterBuffer, ProjectM.Audio.StudioEventInstance& eventInstance)
		ulong local4 = 0
		ulong local5 = 0

		System.Int32 length = parameterBuffer.Length

		if (length > 0)

		    FMOD.RESULT description = eventInstance.getDescription(local5) //(EventDescription& description)

		    T item = eventInstance.Item
		      = .
		      = .
		      = .
		      = .

		    System.String string = .ToString()

		    FMOD.RESULT parameterDescriptionByName = .getParameterDescriptionByName(string, local5) //(String name, PARAMETER_DESCRIPTION& parameter)

		    FMOD.RESULT path = .getPath(local5) //(String& path)

		    System.String string2 = FMOD.StringWrapper.op_Implicit(local5) //(StringWrapper fstring)
		    System.Object[] local20 = new System.Object[5]

		    if (string2 != 0)

		        if (local20 == 0)
                    goto INSN_1847D4407
                endif
		    endif
            
		    local20[0] = string2

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item2 == 0)
                goto INSN_1847D4260
            endif

		    if (item2 == 0)
                goto INSN_1847D4417
            endif

		    INSN_1847D4260:
		    local20[1] = item2

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity) //(EntityManager entityManager, Entity entity)

		    if (debugName == 0)
                goto INSN_1847D42BB
            endif

		    if (debugName == 0)
                goto INSN_1847D4427
            endif

		    INSN_1847D42BB:
		    local20[2] = debugName

		    T item3 = .Item
		      = .

		    if (item3 == 0)
                goto INSN_1847D432C
            endif

		    if (item3 == 0)
                goto INSN_1847D4437
            endif

		    INSN_1847D432C:
		    local20[3] = item3

		    if (local5 == 0)
                goto INSN_1847D4367
            endif

		    if (item3 == 0)
                goto INSN_1847D4447
            endif

		    INSN_1847D4367:
		    local20[4] = local5

		    System.String string3 = System.String.Format("Set parameter "{0}" name: {1} on event: {2} value {3} path: {4}", local20) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string3) //(Object message)
		    local5 += 1

		    System.Int32 length2 = parameterBuffer.Length
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1847D4407:

		INSN_1847D4417:

		INSN_1847D4427:

		INSN_1847D4437:

		INSN_1847D4447:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Audio.StudioEventSystem/<>c__DisplayClass10_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Audio.StudioEventSystem/<>c__DisplayClass10_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Audio.StudioEventInstance studioEventInstance = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Audio.StudioEventSystem componentSystem, ProjectM.Audio.StudioEventSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(StudioEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


