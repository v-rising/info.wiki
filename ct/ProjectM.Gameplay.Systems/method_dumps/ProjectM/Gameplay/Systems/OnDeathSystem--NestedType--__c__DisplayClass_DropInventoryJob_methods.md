Type: <>c__DisplayClass_DropInventoryJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob
	System.Void OriginalLambdaBody()
		Unity.Collections.NativeArray`1<ProjectM.Buff> deathTimerArray = this.deathTimerArray
		ulong local2 = 0
		this. = deathTimerArray

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    T item2 = .Item
		      = .

		    this.Execute()
		    local2 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass23_0& displayClass)
		System.Int64 local2 = 4
		  = displayClass.



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass23_0& displayClass)
		System.Int64 local2 = 4
		  = this.
		displayClass. = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.OnDeathSystem componentSystem, ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass23_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass23_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant9
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001589$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


