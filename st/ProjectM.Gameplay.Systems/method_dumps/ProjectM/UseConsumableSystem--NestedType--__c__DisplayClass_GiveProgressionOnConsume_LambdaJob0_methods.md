Type: <>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0
	System.Void OriginalLambdaBody()
		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> unlockedProgressionBuffer = this.unlockedProgressionBuffer

		ProjectM.ProgressionUtility.UpdateUnlockedBuffers()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UseConsumableSystem/<>c__DisplayClass18_0& displayClass)
		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> unlockedProgressionBuffer = displayClass.unlockedProgressionBuffer
		this.progressionEntity = constant1
		this.unlockedProgressionBuffer = unlockedProgressionBuffer
		this.jobData = unlockedProgressionBuffer
		this.jobData = 
		this.jobData = unlockedProgressionBuffer
		this.jobData = 
		this.jobData = unlockedProgressionBuffer
		this.jobData = 
		this.jobData = unlockedProgressionBuffer
		this.jobData = 
		this.jobData = unlockedProgressionBuffer
		this.jobData = 
		this.jobData = unlockedProgressionBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UseConsumableSystem/<>c__DisplayClass18_0& displayClass)
		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> unlockedProgressionBuffer = this.unlockedProgressionBuffer
		displayClass.progressionEntity = constant1
		displayClass.unlockedProgressionBuffer = unlockedProgressionBuffer
		displayClass.jobData = unlockedProgressionBuffer
		displayClass.jobData = 
		displayClass.jobData = unlockedProgressionBuffer
		displayClass.jobData = 
		displayClass.jobData = unlockedProgressionBuffer
		displayClass.jobData = 
		displayClass.jobData = unlockedProgressionBuffer
		displayClass.jobData = 
		displayClass.jobData = unlockedProgressionBuffer
		displayClass.jobData = 
		displayClass.jobData = unlockedProgressionBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UseConsumableSystem componentSystem, ProjectM.UseConsumableSystem/<>c__DisplayClass18_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0/ProjectM.RunWithoutJobSystem_00000EA4$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


