Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CameraUser& cameraUser, ProjectM.Controller& controller)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = controller.TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean != False)

		    System.Boolean boolean2 = this.HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)
		            this.translations = constant20
		              = boolean3.
		            this.translations = 
		              = boolean3.
		            this.translations = constant20
		              = boolean3.
		            this.translations = 
		              = boolean3.
		            this.translations = constant20
		              = boolean3.
		            this.translations = 
		              = boolean3.
		            this.translations = constant20
		              = boolean3.
		            this.translations = constant20
		              = boolean3.
		            this.translations = 
		              = boolean3.
		            this.translations = constant20
		              = boolean3.
		            this.translations = 
		              = boolean3.
		            this.translations = boolean3

		            T item = .Item
		              = .

		            UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		            System.Single single = mousePosition.z

		            [instruction error - managed method being called is null]
		              = single.

		            ProjectM.Shared.Mathematics.Ray ray = .ScreenPointToRay()

		            Unity.Physics.RaycastInput ray2 = ProjectM.Physics.Raycasting.GetRay()
		              = ray2.
		              = ray2.
		              = ray2.

		            System.Boolean boolean4 = ProjectM.Physics.Raycasting.Single()

		            if (boolean4 != False)
		                this.mouseWorldPosition.z = boolean4
		            endif
                    

		            UnityEngine.Vector3 up = UnityEngine.Vector3.up
		            System.Single single2 = up.z

		            [instruction error - managed method being called is null]
		              = single2.

		            ..ctor()

		            UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		            System.Single single3 = up2.z

		            [instruction error - managed method being called is null]
		              = single3.

		            ..ctor()

		            System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		            UnityEngine.Vector3 up3 = UnityEngine.Vector3.up
		            System.Single single4 = up3.z

		            [instruction error - managed method being called is null]
		              = single4.

		            ..ctor()

		            System.Boolean boolean5 = .Raycast()

		            if (boolean5 == False)
                        goto INSN_1820336F0
                    endif

		            Unity.Mathematics.float3 point = .GetPoint()
		            System.Single single5 = point.z
		            this.mouseWorldPositionPlayerPlane.z = single5

		            INSN_1820336F0:

		            System.Boolean boolean6 = .Raycast()

		            if (boolean6 == False)
                        goto INSN_182033747
                    endif

		            Unity.Mathematics.float3 point2 = .GetPoint()
		            System.Single single6 = point2.z
		            this.mouseWorldPositionPlayerPlaneProjection.z = single6

		            INSN_182033747:

		            System.Boolean boolean7 = .Raycast()

		            if (boolean7 == False)
                        goto INSN_18203379E
                    endif

		            Unity.Mathematics.float3 point3 = .GetPoint()
		            System.Single single7 = point3.z
		            this.mouseWorldPositionPlayerPlaneTerrainProjection.z = single7
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MouseWorldPositionSystem/<>c__DisplayClass6_0& displayClass)
		  = displayClass.
		this.hybridCameraDatas = constant1
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> translations = displayClass.translations
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.translations.m_Cache
		this.translations = translations
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.translations.m_Cache = m_Cache
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld = collisionWorld
		  = displayClass.
		this.collisionWorld.Broadphase = broadphase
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
		displayClass. = collisionWorld
		displayClass.hybridCameraDatas = broadphase
		displayClass. = collisionWorld
		displayClass.translations = broadphase
		displayClass.translations.m_Cache = collisionWorld
		displayClass.collisionWorld = broadphase
		System.Single single = displayClass.mouseWorldPosition.z
		displayClass.collisionWorld.Broadphase = collisionWorld
		this.mouseWorldPosition.z = single
		System.Single single2 = displayClass.mouseWorldPositionPlayerPlane.z
		this.mouseWorldPositionPlayerPlane.z = single2
		System.Single single3 = displayClass.mouseWorldPositionPlayerPlaneProjection.z
		this.mouseWorldPositionPlayerPlaneProjection.z = single3
		System.Single single4 = displayClass.mouseWorldPositionPlayerPlaneTerrainProjection.z
		this.mouseWorldPositionPlayerPlaneTerrainProjection.z = single4
		displayClass. = broadphase
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MouseWorldPositionSystem/<>c__DisplayClass6_0& displayClass)
		  = this.
		displayClass.hybridCameraDatas = constant1
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> translations = this.translations
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.translations.m_Cache
		displayClass.translations = translations
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.translations.m_Cache = m_Cache
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.collisionWorld = collisionWorld
		  = this.
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		displayClass. = collisionWorld
		  = this.
		displayClass. = collisionWorld
		displayClass.hybridCameraDatas = broadphase
		displayClass. = collisionWorld
		displayClass.translations = broadphase
		displayClass.translations.m_Cache = collisionWorld
		displayClass.collisionWorld = broadphase
		System.Single single = this.mouseWorldPosition.z
		displayClass.collisionWorld.Broadphase = collisionWorld
		displayClass.mouseWorldPosition.z = single
		System.Single single2 = this.mouseWorldPositionPlayerPlane.z
		displayClass.mouseWorldPositionPlayerPlane.z = single2
		System.Single single3 = this.mouseWorldPositionPlayerPlaneProjection.z
		displayClass.mouseWorldPositionPlayerPlaneProjection.z = single3
		System.Single single4 = this.mouseWorldPositionPlayerPlaneTerrainProjection.z
		displayClass.mouseWorldPositionPlayerPlaneTerrainProjection.z = single4
		displayClass. = broadphase
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CameraUser cameraUser = runtimes.For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MouseWorldPositionSystem componentSystem, ProjectM.MouseWorldPositionSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MouseWorldPositionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000012AA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MouseWorldPositionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


