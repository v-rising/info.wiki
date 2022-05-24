Type: <>c__DisplayClass_CreateEnableEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_CreateEnableEventsJob
	System.Void OriginalLambdaBody()

		System.Int32 count = .Count

		if (count > 0)

		    Unity.Entities.Entity entity = .Dequeue()

		    ProjectM.DisableWhenNoPlayersInRangeSystem.Enable()

		    System.Int32 count2 = .Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_CreateEnableEventsJob
	System.Void ReadFromDisplayClass(ProjectM.DisableWhenNoPlayersInRangeSystem/<>c__DisplayClass15_0& displayClass)
		EntityCommandBufferSafe local2 = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = local2
		Unity.Collections.NativeQueue`1<Unity.Entities.Entity> local3 = displayClass.enableEntities
		this.enableEntities = local3
		ProjectM.DisableWhenNoPlayersInRangeSystem/Input local4 = displayClass.input
		  = displayClass.
		this.input = local4
		  = displayClass.
		this. = 
		System.Int32 local5 = displayClass.input.GetAttachedBuffer.m_TypeIndex
		this. = local4



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_CreateEnableEventsJob
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_CreateEnableEventsJob
	System.Void ScheduleTimeInitialize(ProjectM.DisableWhenNoPlayersInRangeSystem componentSystem, ProjectM.DisableWhenNoPlayersInRangeSystem/<>c__DisplayClass15_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass15_0& displayClass)
		return


