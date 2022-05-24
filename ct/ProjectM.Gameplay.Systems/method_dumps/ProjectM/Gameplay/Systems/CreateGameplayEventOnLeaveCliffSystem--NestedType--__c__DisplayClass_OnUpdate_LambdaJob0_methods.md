Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, ProjectM.Velocity& velocity, Unity.Entities.DynamicBuffer`1<ProjectM.CreateGameplayEventOnLeaveCliff>& eventBuffer)
		  = translation.
		ulong local6 = 0

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()
		  = lastTranslation.

		System.Single height2 = ProjectM.Physics.Raycasting.GetHeight()

		System.Single height3 = ProjectM.Physics.Raycasting.GetHeight()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		endif
        

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181CD859E
        endif

		ProjectM.CreateGameplayEventOnLeaveCliff item2 = .Item

		ProjectM.GameplayEvent.Create()
		local6 += 1

		System.Int32 length2 = .Length

		INSN_181CD859E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/<>c__DisplayClass4_0& displayClass)
		  = displayClass.
		this.collisionWorld = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		  = displayClass.
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		il2cppMethodInfo. = 
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/<>c__DisplayClass4_0& displayClass)
		  = this.
		displayClass.collisionWorld = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		  = this.
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		il2cppMethodInfo. = 
		il2cppMethodInfo. = constant1
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		il2cppMethodInfo. = 
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.LastTranslation> runtime_lastTranslation = runtimes.runtime_lastTranslation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.CreateGameplayEventOnLeaveCliff> runtime_eventBuffer = runtimes.runtime_eventBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.LastTranslation lastTranslation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem componentSystem, ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateGameplayEventOnLeaveCliffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Rotation_0 = constant10
		this._ComponentDataFromEntity_Rotation_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000011F0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.CreateGameplayEventOnLeaveCliffSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


