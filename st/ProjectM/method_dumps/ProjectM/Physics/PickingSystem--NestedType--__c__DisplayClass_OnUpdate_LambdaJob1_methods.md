Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Picker& picker)
		ulong local3 = 0
		System.Single single = this.mouseWorldPos.z
		  = this.
		Unity.Entities.LookupCache m_Cache = this.getPickParentTag.m_Cache

		System.Boolean boolean = ProjectM.Physics.PickingSystem.TryPick()

		if (boolean == False)
		else
		    picker.HoverPick = local3
		    picker. = m_Cache
		    picker. = boolean
		endif
        
		picker.HasHoverPick = 1
		System.Single single2 = this.mouseWorldPos.z
		  = this.
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PickParentTag> getPickParentTag = this.getPickParentTag
		Unity.Entities.LookupCache m_Cache2 = this.getPickParentTag.m_Cache

		System.Boolean boolean2 = ProjectM.Physics.PickingSystem.TryPick()

		if (boolean2 != False)
            goto INSN_1848B3607
        endif
		picker.HasUnitHoverPick = boolean2

		INSN_1848B3607:
		picker.UnitHoverPick = getPickParentTag
		picker.UnitHoverPick.Position.z = m_Cache2
		picker.UnitHoverPick.Category = boolean2
		picker.HasUnitHoverPick = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Physics.PickingSystem/<>c__DisplayClass2_0& displayClass)
		System.Single local2 = displayClass.cameraPos.z
		Unity.Physics.Broadphase local3 = displayClass.collisionWorld.Broadphase
		Unity.Physics.CollisionWorld local4 = displayClass.collisionWorld
		this. = local2
		System.Single local5 = displayClass.mouseWorldPos.z
		this.collisionWorld = local4
		this.mouseWorldPos.z = local5
		  = displayClass.
		this.collisionWorld.Broadphase = local3
		  = displayClass.
		this. = local4
		  = displayClass.
		this. = local3
		  = displayClass.
		this. = local4
		  = displayClass.
		this. = local3
		this. = local4
		  = displayClass.



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Physics.PickingSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		Unity.Physics.Broadphase local2 = this.collisionWorld.Broadphase
		Unity.Physics.CollisionWorld local3 = this.collisionWorld
		displayClass.cameraPos.z = 
		System.Single local4 = this.mouseWorldPos.z
		displayClass.collisionWorld = local3
		displayClass.mouseWorldPos.z = local4
		  = this.
		displayClass.collisionWorld.Broadphase = local2
		  = this.
		displayClass. = local3
		  = this.
		displayClass. = local2
		  = this.
		displayClass. = local3
		  = this.
		displayClass. = local2
		displayClass. = local3
		  = this.



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Picker picker = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(picker) //(Picker& picker)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Physics.PickingSystem componentSystem, ProjectM.Physics.PickingSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PickingSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Physics.RunWithoutJobSystem_0000235E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Physics.PickingSystem/ProjectM.Physics.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


