Type: <>c__DisplayClass_Update


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void OriginalLambdaBody(ProjectM.Age& age, ProjectM.LifeTime& lifeTime, ProjectM.ModifyMovementSpeedBuff& moveSpeedBuff, ProjectM.ModifyMovementSpeedBuffModification& modification)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    ProjectM.Movement item = this.Item
		    ProjectM.ModifiableBool canMove = item.CanMove
		    ProjectM.ForcePositionData forcePositionData = item.ForcePositionData
		    ProjectM.CurveReference curveX = item.ForcePositionData.CurveX

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    if (moveSpeedBuff.Curve != 0)
		        ProjectM.CurveCollection curveDataMap = this.curveDataMap

		        System.Single single = .Evaluate()
		    endif
            

		    System.Boolean boolean2 = .ModifyModification()

		    this.set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ReadFromDisplayClass(ProjectM.MoveSpeedBuffSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getMovement = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getSpeedModifications = displayClass.getSpeedModifications
		this. = 
		  = displayClass.
		this.getSpeedModifications = getSpeedModifications
		this. = 
		ProjectM.CurveCollection curveDataMap = displayClass.curveDataMap
		this.curveDataMap = curveDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void WriteToDisplayClass(ProjectM.MoveSpeedBuffSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getMovement = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getSpeedModifications = this.getSpeedModifications
		displayClass. = 
		  = this.
		displayClass.getSpeedModifications = getSpeedModifications
		displayClass. = 
		ProjectM.CurveCollection curveDataMap = this.curveDataMap
		displayClass.curveDataMap = curveDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.ModifyMovementSpeedBuff> runtime_moveSpeedBuff = runtimes.runtime_moveSpeedBuff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Age age = runtimes.For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)

		    ProjectM.ModifyMovementSpeedBuff modifyMovementSpeedBuff = .For(local5) //(Int32 i)

		    ProjectM.ModifyMovementSpeedBuffModification modifyMovementSpeedBuffModification = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ScheduleTimeInitialize(ProjectM.MoveSpeedBuffSystem componentSystem, ProjectM.MoveSpeedBuffSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MoveSpeedBuffSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update/ProjectM.RunWithoutJobSystem_00000474$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update <>c__DisplayClass_Update = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MoveSpeedBuffSystem/ProjectM.<>c__DisplayClass_Update>()
		return


