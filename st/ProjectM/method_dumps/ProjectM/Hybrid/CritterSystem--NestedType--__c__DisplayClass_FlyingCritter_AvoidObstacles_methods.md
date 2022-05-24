Type: <>c__DisplayClass_FlyingCritter_AvoidObstacles


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	System.Void OriginalLambdaBody(ProjectM.CritterData& critter, Unity.Transforms.Rotation& rotation, Unity.Transforms.Translation& translation, Unity.Transforms.LocalToWorld& localToWorldVar)
		ProjectM.CritterState state = critter.State
		ulong local6 = 0

		if (state == 1)
		      = translation.

		    Unity.Mathematics.float3 forward = .Forward
		    ulong local9 = 0
		    System.Single single = forward.z
		      = single * .
		      =  * .
		      =  * .
		      =  * .

		    Unity.Mathematics.float3 up = .Up
		    System.Single single2 = up.z
		      = single2 * .
		      =  * .
		      =  * .
		      =  * .
		    ulong local24 = 0

		    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()

		    [instruction error - managed method being called is null]
		      = quaternion.

		    Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		      = ray.
		      = ray.
		      = ray.

		    System.Boolean boolean = ProjectM.Physics.Raycasting.Single()

		    if (boolean == False)
		    else

		        if (boolean == False)
		            System.Single local39 = local36 / 25

		            System.Single single3 = Unity.Mathematics.math.clamp(local39, local24, 1) //(Single x, Single a, Single b)
		            System.Single local41 =  * 2.8274333
		        else
		        endif
                

		        if (boolean == False)
		            System.Single deltaTime = this.deltaTime
		            System.Single currentUpAngle = critter.CurrentUpAngle
		            System.Single local44 = deltaTime * critter.RotationSpeed
		            System.Single local45 = deltaTime * -0.7853982
		            System.Single local46 = local45 * 0.8
		            critter.CurrentUpAngle = currentUpAngle
		            System.Single single4 = this.globalUp.z
		            deltaTime = local44

		            Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()

		            [instruction error - managed method being called is null]
		              = quaternion2.

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		            deltaTime = local44
		            System.Single single5 = float3.z
		            System.Single single6 = this.globalUp.z

		            Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		            [instruction error - managed method being called is null]
		              = quaternion3.
		              =  * .
		              =  * .
		              =  * .
		              =  * .

		            Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalizesafe()
		            deltaTime = local46
		            System.Single single7 = float32.z

		            Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.quaternion.AxisAngle()

		            [instruction error - managed method being called is null]
		              = quaternion4.

		            Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalizesafe()
		            System.Single single8 = float33.z
		              =  * .
		              =  * .
		              =  * .
		              =  * .

		            Unity.Mathematics.float3 float34 = Unity.Mathematics.math.normalizesafe()
		            System.Single single9 = float34.z

		            Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.quaternion.LookRotationSafe()
		            quaternion5.value = constant74
		              = translation.
		            System.Single escapeSpeed = critter.EscapeSpeed
		            System.Single local73 = escapeSpeed * this.deltaTime
		              = local73 * .
		            deltaTime = local73
		              = deltaTime * .
		              = local73 * .
		            currentUpAngle = local73
		            translation. = local73
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		this. = collisionWorld
		  = displayClass.
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		il2cppMethodInfo. = collisionWorld
		il2cppMethodInfo. = broadphase
		System.Single deltaTime = displayClass.deltaTime
		il2cppMethodInfo. = collisionWorld
		this.deltaTime = deltaTime
		System.Single single = displayClass.globalUp.z
		this.globalUp.z = single
		il2cppMethodInfo. = broadphase
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	System.Void WriteToDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		  = this.
		displayClass.collisionWorld = constant1
		  = this.
		displayClass.collisionWorld.Broadphase = 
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
		System.Single deltaTime = this.deltaTime
		il2cppMethodInfo. = constant1
		displayClass.deltaTime = deltaTime
		System.Single single = this.globalUp.z
		displayClass.globalUp.z = single
		il2cppMethodInfo. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.CritterSystem componentSystem, ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CritterSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles/ProjectM.Hybrid.RunWithoutJobSystem_000025BF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles <>c__DisplayClass_FlyingCritter_AvoidObstacles = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_FlyingCritter_AvoidObstacles>()
		return


