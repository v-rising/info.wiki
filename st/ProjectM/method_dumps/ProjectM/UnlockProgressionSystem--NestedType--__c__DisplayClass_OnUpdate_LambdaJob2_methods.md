Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody()
		ulong local1 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    Unity.Entities.Entity item = this.Item

		    System.Boolean boolean = .HasComponent(item) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        ProjectM.ProgressionUtility.UpdateUnlockedBuffers()
		    endif
            
		    local1 += 1

		    System.Int32 length2 = this.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToUpdateProgressionBufferFor = displayClass.entitiesToUpdateProgressionBufferFor
		  = displayClass.
		this.entitiesToUpdateProgressionBufferFor = entitiesToUpdateProgressionBufferFor
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedProgressionElement> unlockedProgressionBufferFromEntity = displayClass.unlockedProgressionBufferFromEntity
		this.unlockedProgressionBufferFromEntity = unlockedProgressionBufferFromEntity
		this. = 
		this.updateProgressionJobData = unlockedProgressionBufferFromEntity
		this.updateProgressionJobData = 
		this.updateProgressionJobData = unlockedProgressionBufferFromEntity
		this.updateProgressionJobData = 
		this.updateProgressionJobData = unlockedProgressionBufferFromEntity
		this.updateProgressionJobData = 
		this.updateProgressionJobData = unlockedProgressionBufferFromEntity
		this.updateProgressionJobData = 
		this.updateProgressionJobData = unlockedProgressionBufferFromEntity
		this.updateProgressionJobData = 
		this.updateProgressionJobData = unlockedProgressionBufferFromEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)
		  = this.
		displayClass.entitiesToUpdateProgressionBufferFor = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedProgressionElement> unlockedProgressionBufferFromEntity = this.unlockedProgressionBufferFromEntity
		displayClass.unlockedProgressionBufferFromEntity = unlockedProgressionBufferFromEntity
		displayClass. = 
		displayClass.updateProgressionJobData = unlockedProgressionBufferFromEntity
		displayClass.updateProgressionJobData = 
		displayClass.updateProgressionJobData = unlockedProgressionBufferFromEntity
		displayClass.updateProgressionJobData = 
		displayClass.updateProgressionJobData = unlockedProgressionBufferFromEntity
		displayClass.updateProgressionJobData = 
		displayClass.updateProgressionJobData = unlockedProgressionBufferFromEntity
		displayClass.updateProgressionJobData = 
		displayClass.updateProgressionJobData = unlockedProgressionBufferFromEntity
		displayClass.updateProgressionJobData = 
		displayClass.updateProgressionJobData = unlockedProgressionBufferFromEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.UnlockProgressionSystem componentSystem, ProjectM.UnlockProgressionSystem/<>c__DisplayClass8_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.RunWithoutJobSystem_00000F8A$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


