Type: <>c__DisplayClass_MergeStatChanges


	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
	System.Void OriginalLambdaBody()
		. = 0

		ProjectM.StatChangeSystem.MergeStatChanges()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
	System.Void ReadFromDisplayClass(ProjectM.StatChangeSystem/<>c__DisplayClass12_0& displayClass)
		this.statChangeEntities = constant1
		Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> statChanges = displayClass.statChanges
		this.statChanges = statChanges
		Unity.Collections.NativeList`1<Unity.Entities.Entity> mergedChangeEntities = displayClass.mergedChangeEntities
		this.mergedChangeEntities = mergedChangeEntities
		Unity.Collections.NativeList`1<ProjectM.StatChangeEvent> mergedChanges = displayClass.mergedChanges
		this.mergedChanges = mergedChanges
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
	System.Void WriteToDisplayClass(ProjectM.StatChangeSystem/<>c__DisplayClass12_0& displayClass)
		displayClass.statChangeEntities = constant1
		Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> statChanges = this.statChanges
		displayClass.statChanges = statChanges
		Unity.Collections.NativeList`1<Unity.Entities.Entity> mergedChangeEntities = this.mergedChangeEntities
		displayClass.mergedChangeEntities = mergedChangeEntities
		Unity.Collections.NativeList`1<ProjectM.StatChangeEvent> mergedChanges = this.mergedChanges
		displayClass.mergedChanges = mergedChanges
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
	System.Void ScheduleTimeInitialize(ProjectM.StatChangeSystem componentSystem, ProjectM.StatChangeSystem/<>c__DisplayClass12_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges/ProjectM.RunWithoutJobSystem_000010FA$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StatChangeSystem/ProjectM.<>c__DisplayClass_MergeStatChanges
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


