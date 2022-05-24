Type: <>c__DisplayClass_OnUpdate_LambdaJob5


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>& alertBuffer)
		ulong local3 = 0

		System.Boolean boolean = .Skip(entity) //(Entity entity)

		if (boolean == False)

		    System.Int32 length = .Length

		    if (length != 0)

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity) //(EntityManager entityManager, Entity entity)

		        System.String string = System.String.Concat("Alert buffer for ", debugName, ":") //(String str0, String str1, String str2)

		        UnityEngine.Debug.Log(string) //(Object message)
		        ulong local15 = 0

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            T item = .Item
		              = .

		            Unity.Entities.EntityManager entityManager2 = .EntityManager

		            System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName()

		            System.String string2 = System.String.Format("{0}: {1}", debugName2, debugName2) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.Log(string2) //(Object message)
		            local15 += 1

		            System.Int32 length3 = .Length
		        endif
                

		        UnityEngine.Debug.Log("") //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ReadFromDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void WriteToDisplayClass(ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ScheduleTimeInitialize(ProjectM.ShowAiSystem componentSystem, ProjectM.ShowAiSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ShowAiSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5 <>c__DisplayClass_OnUpdate_LambdaJob5 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ShowAiSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>()
		return


