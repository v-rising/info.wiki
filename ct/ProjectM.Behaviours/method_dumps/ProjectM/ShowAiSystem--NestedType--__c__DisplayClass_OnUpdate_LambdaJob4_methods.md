Type: <>c__DisplayClass_OnUpdate_LambdaJob4


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AggroConsumer& aggroConsumer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>& aggroBuffer)

		System.Boolean boolean = .Skip(entity) //(Entity entity)

		if (boolean == False)

		    System.Int32 length = .Length

		    if (length != 0)
		        System.String[] local8 = new System.String[5]

		        if ("Aggro buffer for " != 0)

		            if ("Aggro buffer for " == 0)
                        goto INSN_181ADD2C8
                    endif
		        endif
                
		        local8[0] = "Aggro buffer for "

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity) //(EntityManager entityManager, Entity entity)

		        if (debugName == 0)
                    goto INSN_181ADCEC3
                endif

		        if (debugName == 0)
                    goto INSN_181ADD2E8
                endif

		        INSN_181ADCEC3:
		        local8[1] = debugName

		        if (" (target: " == 0)
                    goto INSN_181ADCF07
                endif

		        if (" (target: " == 0)
                    goto INSN_181ADD308
                endif

		        INSN_181ADCF07:
		        local8[2] = " (target: "
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager2 = .EntityManager
		          = aggroConsumer.

		        System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName(entityManager2, local13) //(EntityManager entityManager, Entity entity)

		        if (debugName2 == 0)
                    goto INSN_181ADCF62
                endif

		        if (debugName2 == 0)
                    goto INSN_181ADD328
                endif

		        INSN_181ADCF62:
		        local8[3] = debugName2

		        if ("):" == 0)
                    goto INSN_181ADCFA6
                endif

		        if ("):" == 0)
                    goto INSN_181ADD348
                endif

		        INSN_181ADCFA6:
		        local8[4] = "):"

		        System.String string = System.String.Concat(local8) //(String[] values)

		        UnityEngine.Debug.Log(string) //(Object message)
		        ulong local20 = 0

		        System.Int32 length2 = string.Length

		        if (length2 <= 0)
                    goto INSN_181ADD27F
                endif

		        T item = string.Item
		          = .
		          = .
		        System.Object[] local23 = new System.Object[5]
		        ulong local24 = 0

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.String debugName3 = UnsafeEntityManagerUtility.GetDebugName(entityManager3, local24) //(EntityManager entityManager, Entity entity)

		        if (debugName3 == 0)
                    goto INSN_181ADD0B5
                endif

		        if (debugName3 == 0)
                    goto INSN_181ADD368
                endif

		        INSN_181ADD0B5:
		        local23[0] = debugName3

		        if (debugName3 == 0)
                    goto INSN_181ADD108
                endif

		        if (debugName3 == 0)
                    goto INSN_181ADD378
                endif

		        INSN_181ADD108:
		        local23[1] = debugName3

		        if (debugName3 == 0)
                    goto INSN_181ADD15B
                endif

		        if (debugName3 == 0)
                    goto INSN_181ADD388
                endif

		        INSN_181ADD15B:
		        local23[2] = debugName3

		        if (debugName3 == 0)
                    goto INSN_181ADD1AE
                endif

		        if (debugName3 == 0)
                    goto INSN_181ADD398
                endif

		        INSN_181ADD1AE:
		        local23[3] = debugName3

		        System.Single value = .Value

		        if (local30 == 0)
                    goto INSN_181ADD207
                endif

		        if (local30 == 0)
                    goto INSN_181ADD3A8
                endif

		        INSN_181ADD207:
		        local23[4] = local30

		        System.String string2 = System.String.Format("[{0}] proximity: {1}, damage: {2}, external: {3}, value: {4}", local23) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string2) //(Object message)
		        local20 += 1

		        System.Int32 length3 = string2.Length

		        INSN_181ADD27F:

		        UnityEngine.Debug.Log("") //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_181ADD2C8:

		    INSN_181ADD2E8:

		    INSN_181ADD308:

		    INSN_181ADD328:

		    INSN_181ADD348:

		    INSN_181ADD368:

		    INSN_181ADD378:

		    INSN_181ADD388:

		    INSN_181ADD398:

		    INSN_181ADD3A8:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ReadFromDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void WriteToDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroBuffer> runtime_aggroBuffer = runtimes.runtime_aggroBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AggroConsumer aggroConsumer = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ScheduleTimeInitialize(ProjectM.ShowAiSystem componentSystem, ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAiSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4 <>c__DisplayClass_OnUpdate_LambdaJob4 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4>()
		return


