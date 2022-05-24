Type: <>c__DisplayClass_UpdateCrittersDOTS


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	System.Void OriginalLambdaBody(ProjectM.CritterData& critter, Unity.Transforms.Rotation& rotation, Unity.Transforms.Translation& translation, Unity.Entities.Entity& entity, Unity.Transforms.LocalToWorld& localToWorldVar)

		if (critter.IsTame == False)
		    ProjectM.CritterState state = critter.State

		    if (state <= 10)
		         += constant7

		        if (critter.CanBeSteppedOn != False)

		            if (constant9 != 0)
		                  = translation.
		                  = this.
		                  = this.
		                System.Single stepCollisionSphereRadiusSq = critter.StepCollisionSphereRadiusSq
		                critter.State = 11
		            endif
                    
		            System.Single deltaTime = this.deltaTime
		            critter.CurrentAggroTime = deltaTime
		            critter.State = 3
		            return

		            if (critter.CanBeSteppedOn == False)
                        goto INSN_184706991
                    endif

		            if (constant12 == 0)
                        goto INSN_184706991
                    endif
		              = translation.
		              = this.
		            System.Single stepCollisionSphereRadiusSq2 = critter.StepCollisionSphereRadiusSq
		            critter.State = 11

		            INSN_184706991:
		            System.Single deltaTime2 = this.deltaTime
		            critter.CurrentAliveTime = deltaTime2

		            if (deltaTime2 >= critter.Lifetime)
                        goto INSN_184706D36
                    endif
		              = translation.
		              = translation.
		              = translation.

		            Unity.Mathematics.float3 forward = .Forward
		            ulong local13 = 0

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		              = translation.
		              = translation.
		              = translation.

		            Unity.Mathematics.float3 position = .Position
		            System.Single single = position.z

		            Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalizesafe()
		            System.Single single2 = float32.z
		            System.Single currentAliveTime = critter.CurrentAliveTime
		            ulong local26 = 0
		            System.Boolean local27 = critter.EscapesByFlying != local26
		            critter.State = local27
		              =  * .
		              =  * .
		            System.Single rotationSpeed = critter.RotationSpeed
		            System.Single local29 = rotationSpeed * this.deltaTime

		            Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()

		            [instruction error - managed method being called is null]
		              = quaternion.

		            Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalizesafe()
		              = translation.
		            System.Single single3 = float33.z
		              = translation.
		              = translation.

		            Unity.Mathematics.float3 up = .Up

		            Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.LookRotationSafe()
		            rotation.Value = constant40
		            return

		            INSN_184706D36:
		            ulong local44 = 0
		            System.Boolean local45 =  != local44
		            single3. = local45
		            return

		            if ( == 0)
                        goto INSN_184706DB7
                    endif

		            if (constant44 == 0)
                        goto INSN_184706DB7
                    endif
		              = translation.
		              = this.
		              = this.
		              = single3.
		            single3. = 11

		            INSN_184706DB7:
		            System.Single deltaTime3 = this.deltaTime
		            single3. = deltaTime3
		            single3. = 6
		            return
		            System.Single deltaTime4 = this.deltaTime
		            single3. = deltaTime4
		            single3. = 7
		            return
		            ulong local48 = 0
		            single3. = 8
		            single3. = local48
		            return
		            ulong local49 = 0
		            single3. = 9
		            single3. = local49
		            return
		            System.Single deltaTime5 = this.deltaTime
		            single3. = deltaTime5
		            ulong local51 = 0
		            single3. = 12
		            single3. = local51
		            return
		            System.Single deltaTime6 = this.deltaTime
		            single3. = deltaTime6
		            single3. = 10
		        endif
                
		        return
		         += 28
		        System.Int64 local53 =  * 0x4706D52
		         += 45

		        if (deltaTime6 <= )
                    goto INSN_184706F38
                endif



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		System.Boolean localPlayerMoving = displayClass.localPlayerMoving
		this.localPlayerMoving = localPlayerMoving
		  = displayClass.
		this. = localPlayerMoving
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	System.Void WriteToDisplayClass(ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)
		displayClass.localPlayerMoving = constant1
		  = this.
		displayClass. = constant1
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CritterData critterData = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Entities.Entity entity = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.CritterSystem componentSystem, ProjectM.Hybrid.CritterSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CritterSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS/ProjectM.Hybrid.RunWithoutJobSystem_000025B6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS <>c__DisplayClass_UpdateCrittersDOTS = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.CritterSystem/ProjectM.Hybrid.<>c__DisplayClass_UpdateCrittersDOTS>()
		return


