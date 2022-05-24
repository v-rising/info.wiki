Type: <>c__DisplayClass_CreateSliceAndSetUpdated


	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
	System.Void OriginalLambdaBody()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		System.Int32 length = this.Length
		System.Int32 aiUpdatesPerFrame = this.aiUpdatesPerFrame
		if (length < aiUpdatesPerFrame) aiUpdatesPerFrame = length

		Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry> nativeSlice = Unity.Collections.NativeSliceExtensions.Slice<ProjectM.AiPrioritizationSystem/Entry>()
		ulong local8 = 0
		this.slice = constant19

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item

		    T item2 = .Item
		      = .

		    .set_Item()
		    local8 += 1

		    System.Int32 length3 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
	System.Void ReadFromDisplayClass(ProjectM.AiPrioritizationSystem/<>c__DisplayClass16_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.AiPrioritizationSystem/Entry> list = displayClass.list
		System.Int32 aiUpdatesPerFrame = displayClass.aiUpdatesPerFrame
		Unity.Entities.LookupCache m_Cache = displayClass.getAiPrioritizationState.m_Cache
		this.aiUpdatesPerFrame = aiUpdatesPerFrame
		this.list = list
		Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry> slice = displayClass.slice
		this.slice = slice
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiPrioritization_State> getAiPrioritizationState = displayClass.getAiPrioritizationState
		this.getAiPrioritizationState = getAiPrioritizationState
		this.getAiPrioritizationState.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
	System.Void WriteToDisplayClass(ProjectM.AiPrioritizationSystem/<>c__DisplayClass16_0& displayClass)
		System.Int32 aiUpdatesPerFrame = this.aiUpdatesPerFrame
		Unity.Entities.LookupCache m_Cache = this.getAiPrioritizationState.m_Cache
		displayClass.aiUpdatesPerFrame = aiUpdatesPerFrame
		displayClass.list = constant1
		Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry> slice = this.slice
		displayClass.slice = slice
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiPrioritization_State> getAiPrioritizationState = this.getAiPrioritizationState
		displayClass.getAiPrioritizationState = getAiPrioritizationState
		displayClass.getAiPrioritizationState.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
	System.Void ScheduleTimeInitialize(ProjectM.AiPrioritizationSystem componentSystem, ProjectM.AiPrioritizationSystem/<>c__DisplayClass16_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated/ProjectM.RunWithoutJobSystem_00000087$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


