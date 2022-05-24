Type: <>c__DisplayClass_PullScreenEdgeIconData


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.ScreenEdgeIcon& screenEdgeIcon)
		  = translation.

		Unity.Mathematics.float3 tilePositionWithHeight = ProjectM.UI.HUDEdgeSystem.GetTilePositionWithHeight()
		Unity.Entities.EntityManager entityManager = this.entityManager

		System.Boolean boolean = ProjectM.MapUtils.TryGetPositionWorldZone()

		if (this.playerZoneType == boolean)

		    if (screenEdgeIcon.OnlyShowIfOwner != False)

		        System.Boolean boolean2 = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.EntityOwner componentData = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)

		            [instruction error - managed method being called is null]

		            if (componentData != 0)

		                [instruction error - managed method being called is null]

		                if (componentData != 0)
                            goto INSN_181D7126C
                        endif
		            endif
                    

		            if (screenEdgeIcon.OnlyShowIfAlly == False)
                        goto INSN_181D711F6
                    endif

		            System.Boolean boolean3 = .HasTeam(entity) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_181D7125C
                    endif

		            ProjectM.Team team = .GetTeam()
		              = team.

		            System.Int32 alliedUsersCount = .GetAlliedUsersCount()

		            if (alliedUsersCount <= 0)
                        goto INSN_181D711F6
                    endif
		              = this.

		            System.Boolean isAllies = .IsAllies()

		            if (isAllies == False)
                        goto INSN_181D7125C
                    endif

		            INSN_181D711F6:

		            System.Single single = Unity.Mathematics.math.distance()

		            .Add()

		            INSN_181D7125C:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	System.Void ReadFromDisplayClass(ProjectM.UI.HUDEdgeSystem/<>c__DisplayClass9_0& displayClass)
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
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		il2cppMethodInfo. = constant1
		this.entityManager = entityManager
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> terrainChunkMetadatas = displayClass.terrainChunkMetadatas
		ProjectM.Terrain.WorldZone playerZoneType = displayClass.playerZoneType
		il2cppMethodInfo. = 
		this.playerZoneType = playerZoneType
		Unity.Entities.Entity controlledEntity = displayClass.localUser.ControlledEntity
		  = displayClass.
		this.terrainChunkMetadatas = terrainChunkMetadatas
		ProjectM.UI.UIDataSystem/LocalUserData localUser = displayClass.localUser
		this.localUser = localUser
		Unity.Mathematics.float3 characterPosition = displayClass.localUser.CharacterPosition
		this.localUser.ControlledEntity = controlledEntity
		  = displayClass.
		this.localUser.CharacterPosition = characterPosition
		System.Single single = displayClass.localUser.ControlledPosition.y
		this. = controlledEntity
		  = displayClass.
		this.localUser.ControlledPosition.y = single
		  = displayClass.
		this. = controlledEntity
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this. = single
		this. = playerZoneType
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		System.Single scaleFactor = displayClass.scaleFactor
		this.scaleFactor = scaleFactor
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<ScreenEdgeIconEntry/Data> elements = displayClass.elements
		this.teamChecker._TeamsChecked = _TeamsChecked
		this.elements = elements
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	System.Void WriteToDisplayClass(ProjectM.UI.HUDEdgeSystem/<>c__DisplayClass9_0& displayClass)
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
		Unity.Entities.EntityManager entityManager = this.entityManager
		il2cppMethodInfo. = constant1
		displayClass.entityManager = entityManager
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> terrainChunkMetadatas = this.terrainChunkMetadatas
		ProjectM.Terrain.WorldZone playerZoneType = this.playerZoneType
		il2cppMethodInfo. = 
		displayClass.playerZoneType = playerZoneType
		Unity.Entities.Entity controlledEntity = this.localUser.ControlledEntity
		  = this.
		displayClass.terrainChunkMetadatas = terrainChunkMetadatas
		ProjectM.UI.UIDataSystem/LocalUserData localUser = this.localUser
		displayClass.localUser = localUser
		Unity.Mathematics.float3 characterPosition = this.localUser.CharacterPosition
		displayClass.localUser.ControlledEntity = controlledEntity
		  = this.
		displayClass.localUser.CharacterPosition = characterPosition
		System.Single single = this.localUser.ControlledPosition.y
		displayClass. = controlledEntity
		  = this.
		displayClass.localUser.ControlledPosition.y = single
		  = this.
		displayClass. = controlledEntity
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass. = single
		displayClass. = playerZoneType
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		System.Single scaleFactor = this.scaleFactor
		displayClass.scaleFactor = scaleFactor
		displayClass.teamChecker = teamChecker
		Unity.Collections.NativeList`1<ScreenEdgeIconEntry/Data> elements = this.elements
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		displayClass.elements = elements
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.ScreenEdgeIcon screenEdgeIcon = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	System.Void ScheduleTimeInitialize(ProjectM.UI.HUDEdgeSystem componentSystem, ProjectM.UI.HUDEdgeSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HUDEdgeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData/ProjectM.UI.RunWithoutJobSystem_00000D86$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData <>c__DisplayClass_PullScreenEdgeIconData = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.HUDEdgeSystem/ProjectM.UI.<>c__DisplayClass_PullScreenEdgeIconData>()
		return


