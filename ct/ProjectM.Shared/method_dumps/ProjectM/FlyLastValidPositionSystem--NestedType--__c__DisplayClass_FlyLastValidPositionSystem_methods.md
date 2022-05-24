Type: <>c__DisplayClass_FlyLastValidPositionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CanFly& canFly, Unity.Transforms.Translation& translation)

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		if (boolean != False)
		      = translation.
		    System.Int32 108 = 108
		      = this.
		    System.Single single = this.offset.z

		    .set_Start()
		    System.Single single2 = this.offset.z

		    .set_End()
		      = translation.
		    ulong local14 = 0
		    System.Int32 64 = 64

		    System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		    Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		      = ray.
		      = ray.
		      = ray.

		    System.Boolean boolean2 = .HasTeam(entity) //(Entity entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = ProjectM.Physics.Raycasting.Single()

		        if (boolean3 != False)

		            System.Boolean boolean4 = .HasTeam(entity) //(Entity entity)

		            if (boolean4 != False)

		                ProjectM.Team team = .GetTeam()
		                  = team.

		                ProjectM.Team team2 = .GetTeam()
		                  = team2.

		                System.Boolean isAllies = .IsAllies()
		            endif
                    
		            entity.Index = height
		            entity. = boolean
		            entity. = height
		            entity. = boolean
		            entity. = height
		            entity. = boolean
		            entity. = height
		            entity. = boolean
		            entity. = height
		            entity. = boolean
		            entity. = height

		            System.Boolean boolean5 = ProjectM.Tiles.TileMapCollisionMath.CheckStaticCircle()

		            if (boolean5 != False)
                        goto INSN_181CF2EF4
                    endif

		            if (1 == 0)
                        goto INSN_181CF2EF4
                    endif

		            if (height <= -50)
                        goto INSN_181CF2EF4
                    endif

		            System.Boolean boolean6 = ProjectM.Physics.Raycasting.Single()

		            if (boolean6 != False)
                        goto INSN_181CF2EF4
                    endif
		              = translation.
		            canFly.LastValidPosition.z = boolean6
		            canFly.LastValidPosition.y = height

		            INSN_181CF2EF4:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	System.Void ReadFromDisplayClass(ProjectM.FlyLastValidPositionSystem/<>c__DisplayClass5_0& displayClass)
		  = displayClass.
		Unity.Physics.Broadphase local2 = displayClass.collisionWorld.Broadphase
		Unity.Physics.CollisionWorld local3 = displayClass.collisionWorld
		this. = 
		System.Single local4 = displayClass.offset.z
		this.collisionWorld = local3
		this.offset.z = local4
		  = displayClass.
		this.collisionWorld.Broadphase = local2
		  = displayClass.
		this. = local3
		  = displayClass.
		this. = local2
		  = displayClass.
		this. = local3
		  = displayClass.
		this. = local2
		this. = local3
		  = displayClass.



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	System.Void WriteToDisplayClass(ProjectM.FlyLastValidPositionSystem/<>c__DisplayClass5_0& displayClass)
		  = this.
		Unity.Physics.Broadphase local2 = this.collisionWorld.Broadphase
		Unity.Physics.CollisionWorld local3 = this.collisionWorld
		displayClass. = 
		System.Single local4 = this.offset.z
		displayClass.collisionWorld = local3
		displayClass.offset.z = local4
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

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CanFly canFly = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	System.Void ScheduleTimeInitialize(ProjectM.FlyLastValidPositionSystem componentSystem, ProjectM.FlyLastValidPositionSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FlyLastValidPositionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem/ProjectM.RunWithoutJobSystem_0000074B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem <>c__DisplayClass_FlyLastValidPositionSystem = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FlyLastValidPositionSystem/ProjectM.<>c__DisplayClass_FlyLastValidPositionSystem>()
		return


