Type: <>c__DisplayClass_GroundCritter_AvoidObstacles


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	System.Void OriginalLambdaBody(ProjectM.CritterData& critter, Unity.Transforms.Rotation& rotation, Unity.Transforms.Translation& translation, Unity.Transforms.LocalToWorld& localToWorldVar)
		ProjectM.CritterState state = critter.State

		if (state == 1)

		    Unity.Mathematics.float3 up = .Up
		    ulong local8 = 0
		    System.Single single = up.z
		      = single * .
		    ulong local10 = 0
		    ulong local11 = 0

		    Unity.Mathematics.float3 forward = .Forward
		    System.Single single2 = forward.z
		      = single2 * .
		    ulong local17 = 0
		      = translation.

		    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()

		    [instruction error - managed method being called is null]
		      = this.
		      = quaternion.
		      = this.
		    System.Single local27 = quaternion * 5
		      = this.
		      = this.
		      = this.
		      = this.
		      = this.
		      = this.
		      = this.
		      = this.
		    System.Single local28 =  * 5

		    ProjectM.Tiles.TileMapCollisionMath/CollisionData collisionData = ProjectM.Tiles.TileMapCollisionMath.CheckMovingCircle()

		    if (quaternion == 0)
		    else

		        if (quaternion == 0)

		            System.Single single3 = Unity.Mathematics.math.clamp(local11, local17, 1) //(Single x, Single a, Single b)
		            System.Single local33 =  * 2.8274333
		        else
		        endif
                

		        if (quaternion == 0)
		            System.Single local34 =  * this.deltaTime
		            System.Single local35 = local34 * critter.RotationSpeed
		            local27 = local35

		            Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()

		            [instruction error - managed method being called is null]
		              = quaternion2.

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe(local8, local8) //(float3 x, float3 defaultvalue)
		            System.Single single4 = float3.z

		            Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.LookRotationSafe()
		            rotation.Value = constant59
		              = translation.
		            System.Single escapeSpeed = critter.EscapeSpeed
		            System.Single local45 = escapeSpeed * this.deltaTime
		            translation. = quaternion3
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		this.mapData = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		System.Single deltaTime = displayClass.deltaTime
		this. = 
		this.deltaTime = deltaTime
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	System.Void WriteToDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		System.Single deltaTime = this.deltaTime
		  = this.
		displayClass.deltaTime = deltaTime
		displayClass.mapData = constant1
		  = this.
		displayClass.mapData = 
		  = this.
		displayClass.mapData = constant1
		  = this.
		displayClass.mapData = 
		  = this.
		displayClass.mapData = constant1
		  = this.
		displayClass.mapData = 
		  = this.
		displayClass.mapData = constant1
		  = this.
		displayClass.mapData = constant1
		  = this.
		displayClass.mapData = 
		  = this.
		displayClass.mapData = constant1
		displayClass.mapData = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CritterData critterData = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.CritterSystem componentSystem, ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CritterSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles/ProjectM.Hybrid.RunWithoutJobSystem_000025D1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles <>c__DisplayClass_GroundCritter_AvoidObstacles = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_GroundCritter_AvoidObstacles>()
		return


