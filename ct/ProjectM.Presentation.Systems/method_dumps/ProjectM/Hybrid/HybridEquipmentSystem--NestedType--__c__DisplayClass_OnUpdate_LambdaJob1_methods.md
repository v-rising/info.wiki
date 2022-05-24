Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.HybridCurrentCustomization& currentCustomization, ProjectM.Hybrid.HybridModel& hybridModel)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    ProjectM.CustomizationFeatures item = .Item
		    ulong local6 = 0

		    ProjectM.Hybrid.HybridEquipmentSystem.CheckCustomization()

		    ProjectM.Hybrid.HybridEquipmentSystem.CheckCustomization()

		    ProjectM.Hybrid.HybridEquipmentSystem.CheckCustomization()

		    ProjectM.Hybrid.HybridEquipmentSystem.CheckCustomization()

		    ProjectM.Hybrid.HybridEquipmentSystem.CheckCustomization()

		    ProjectM.Hybrid.HybridEquipmentSystem.CheckCustomization()

		    ProjectM.Hybrid.HybridEquipmentSystem.CheckCustomization()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.HybridEquipmentSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange> attachmentChanges = displayClass.attachmentChanges
		this.attachmentChanges = attachmentChanges
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Hybrid.HybridEquipmentSystem/<>c__DisplayClass10_0& displayClass)
		displayClass.attachmentChanges = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.HybridCurrentCustomization hybridCurrentCustomization = .For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.HybridEquipmentSystem componentSystem, ProjectM.Hybrid.HybridEquipmentSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HybridEquipmentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CustomizationFeatures> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CustomizationFeatures>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CustomizationFeatures_0 = constant10
		this._ComponentDataFromEntity_CustomizationFeatures_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Hybrid.RunWithoutJobSystem_00000037$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


