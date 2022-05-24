Type: RoofTestSceneBootstrapNew


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	Unity.Entities.EntityManager get_EntityManager()
		Unity.Entities.World _World = this._World

		Unity.Entities.EntityManager entityManager = _World.EntityManager
		return entityManager
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	System.Void OnEnable()
		ulong local1 = 0
		System.Int32 32 = 32

		Unity.Entities.World world = ProjectM.CustomWorldSpawning.SpawnAndSetupBasicWorld(32, local1, True) //(WorldType worldType, String customName, Boolean registerUpdateAndRenderInPlayerLoop)
		this._World = world
		Unity.Entities.BlobAssetStore blobAssetStore = new Unity.Entities.BlobAssetStore()

		blobAssetStore..ctor()
		this._BlobAssetStore = blobAssetStore
		Unity.Entities.World _World = this._World

		ProjectM.CastleBuilding.RoomRoofUpdateSystem existingSystem = _World.GetExistingSystem<ProjectM.CastleBuilding.RoomRoofUpdateSystem>()
		existingSystem.RequireWalls = False
		Unity.Entities.World _World2 = this._World

		Unity.Entities.EntityManager entityManager = _World2.EntityManager

		Unity.Entities.Entity entity = .CreateEntity()
		Unity.Entities.World _World3 = this._World
		this._SingletonEntity = entity

		Unity.Entities.EntityManager entityManager2 = _World3.EntityManager

		System.Boolean boolean = .AddComponentData<ProjectM.Roofs.EnableRoomRoofDebuggingSingleton>()
		Unity.Entities.World _World4 = this._World
		Unity.Entities.BlobAssetStore _BlobAssetStore = this._BlobAssetStore
		ProjectM.TemporaryConversionSettings temporaryConversionSettings = new ProjectM.TemporaryConversionSettings()

		temporaryConversionSettings..ctor(_World4, 4, _BlobAssetStore) //(World destinationWorld, ConversionFlags conversionFlags, BlobAssetStore blobAssetStore)
		ProjectM.Roofs.RoofTileTestAuthoring roofBootstrapPrefab = this.RoofBootstrapPrefab

		UnityEngine.GameObject gameObject = roofBootstrapPrefab.gameObject

		Unity.Entities.Entity entity2 = Unity.Entities.GameObjectConversionUtility.ConvertGameObjectHierarchy(gameObject, temporaryConversionSettings) //(GameObject root, GameObjectConversionSettings settings)
		Unity.Entities.World _World5 = this._World

		Unity.Entities.EntityManager entityManager3 = _World5.EntityManager

		ProjectM.Roofs.RoofTestData componentData = .GetComponentData<ProjectM.Roofs.RoofTestData>()
		Unity.Entities.World _World6 = this._World
		this._TestData = constant37

		ProjectM.PrefabCollectionSystem existingSystem2 = _World6.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.Roofs.RoofTileTestAuthoring roofBootstrapPrefab2 = this.RoofBootstrapPrefab
		UnityEngine.GameObject castleRoomPrefab = roofBootstrapPrefab2.CastleRoomPrefab

		ProjectM.PrefabGuidComponent component = castleRoomPrefab.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash
		existingSystem2.CastleRoomPrefabGUID = guidHash
		Unity.Entities.World _World7 = this._World

		_World7.Update()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	System.Void OnDisable()
		Unity.Entities.World _World = this._World

		Unity.Entities.ScriptBehaviourUpdateOrder.RemoveWorldFromCurrentPlayerLoop(_World) //(World world)
		Unity.Entities.World _World2 = this._World

		System.Boolean isCreated = _World2.IsCreated

		if (isCreated != False)
		    Unity.Entities.World _World3 = this._World

		    _World3.Dispose()
		endif
        
		Unity.Entities.BlobAssetStore _BlobAssetStore = this._BlobAssetStore

		_BlobAssetStore.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	System.Void Update()
		Unity.Entities.World _World = this._World

		Unity.Entities.EntityManager entityManager = _World.EntityManager

		_World.SetComponentData<ProjectM.Roofs.EnableRoomRoofDebuggingSingleton>()
		ulong local9 = 0

		System.Boolean mouseButtonDown = UnityEngine.Input.GetMouseButtonDown(local9) //(Int32 button)

		if (mouseButtonDown != False)

		    UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("Camera") //(String name)

		    UnityEngine.Camera component = gameObject.GetComponent<UnityEngine.Camera>()

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		    System.Single single = mousePosition.z

		    UnityEngine.Ray ray = single.ScreenPointToRay()

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single2 = up.z

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		    single..ctor()

		    System.Boolean boolean = single.Raycast()

		    if (boolean != False)

		        [instruction error - managed method being called is null]
		          = boolean.

		        [instruction error - managed method being called is null]
		          = boolean.
		          =  * .
		          =  * .

		        if ( < 10)

		            if (single2 < 1.401298464324817E-44)
		                System.Collections.Generic.Dictionary`2<Unity.Mathematics.int2,Unity.Entities.Entity> _Floors = this._Floors

		                System.Boolean boolean2 = _Floors.TryGetValue()
		                Unity.Entities.World _World2 = this._World

		                if (boolean2 != False)
                            goto INSN_185E804B8
                        endif

		                Unity.Entities.EntityManager entityManager2 = _World2.EntityManager

		                Unity.Entities.Entity entity = _World2.Instantiate()
		                Unity.Entities.World _World3 = this._World

		                Unity.Entities.EntityManager entityManager3 = _World3.EntityManager
		                ulong local41 = 0

		                [instruction error - managed method being called is null]
		                  = entityManager3.

		                _World3.SetComponentData<Unity.Transforms.Translation>(entity, local41) //(Entity entity, T componentData)
		                System.Collections.Generic.Dictionary`2<Unity.Mathematics.int2,Unity.Entities.Entity> _Floors2 = this._Floors
		                throw new System.NullReferenceException()
		            endif
                    
		            return

		            INSN_185E804B8:

		            [instruction error - managed method being called is null]

		            ProjectM.Shared.DestroyUtility.Destroy()
		            System.Collections.Generic.Dictionary`2<Unity.Mathematics.int2,Unity.Entities.Entity> _Floors3 = this._Floors

		            System.Boolean boolean3 = _Floors3.Remove()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	System.Void OnDrawGizmos()

		if (this.FloorGizmoMode != 0)
		    ulong local1 = 0
		    ulong local3 = 0
		    System.Collections.Generic.Dictionary`2<Unity.Mathematics.int2,Unity.Entities.Entity> _Floors = this._Floors
		    throw new System.NullReferenceException()
		    ProjectM.Roofs.RoofTestSceneBootstrapNew/FloorMode floorGizmoMode = this.FloorGizmoMode

		    if (floorGizmoMode != 2)

		        if (floorGizmoMode == 1)

		            if (local5 == 0)

		                UnityEngine.Color red = UnityEngine.Color.red
		            else

		                UnityEngine.Color green = UnityEngine.Color.green
		            else

		                if (local5 == 0)

		                    UnityEngine.Color red2 = UnityEngine.Color.red
		                else

		                    UnityEngine.Color green2 = UnityEngine.Color.green
		                endif
                        

		                UnityEngine.Gizmos.set_color()

		                UnityEngine.Gizmos.DrawCube()
		            endif
                    
		            local3 += 1
		            local1 += 1

		            UnityEngine.Color white = UnityEngine.Color.white

		            UnityEngine.Gizmos.set_color()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	UnityEngine.Vector3 GetBlockCenterWorldPos(Unity.Mathematics.int2 blockTile, System.Boolean offsetHalfWorld)
		this. = 0
		System.Single local3 =  * 5
		this. = local3
		System.Single local4 = local3 * 5
		this. = local4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	System.Void OnDrawGizmosSelected()

		this.OnDrawGizmos()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrapNew
	System.Void .ctor()
		this.RoofGizmoMode = 2
		this.FloorGizmoMode = 2
		System.Collections.Generic.Dictionary`2<Unity.Mathematics.int2,Unity.Entities.Entity> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Mathematics.int2,Unity.Entities.Entity>()

		dictionary..ctor()
		this._Floors = dictionary

		base..ctor()
		return


