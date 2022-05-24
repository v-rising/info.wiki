Type: RagdollTestSceneBootstrap


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RagdollTestSceneBootstrap
	System.Void OnEnable()
		ulong local1 = 0
		System.Int32 16 = 16

		Unity.Entities.World world = ProjectM.CustomWorldSpawning.SpawnAndSetupBasicWorld(16, local1, True) //(WorldType worldType, String customName, Boolean registerUpdateAndRenderInPlayerLoop)
		this._World = world
		Unity.Entities.World _World = this._World

		Unity.Scenes.SceneSystem existingSystem = _World.GetExistingSystem<Unity.Scenes.SceneSystem>()
		Unity.Scenes.SubScene subScene = this.SubScene
		Unity.Entities.Hash128 _SceneGUID = subScene._SceneGUID
		ulong local9 = 0

		Unity.Entities.Entity entity = existingSystem.LoadSceneAsync(_SceneGUID, local9) //(Hash128 sceneGUID, LoadParameters parameters)
		Unity.Entities.BlobAssetStore blobAssetStore = new Unity.Entities.BlobAssetStore()

		blobAssetStore..ctor()
		this._BlobAssetStore = blobAssetStore
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RagdollTestSceneBootstrap
	System.Void Update()
		UnityEngine.KeyCode spawnKey = this.SpawnKey
		ulong local2 = 0

		System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(spawnKey) //(KeyCode key)

		if (keyDownInt == False)
		    UnityEngine.KeyCode nextKey = this.NextKey

		    System.Boolean keyDownInt2 = UnityEngine.Input.GetKeyDownInt(nextKey) //(KeyCode key)

		    if (keyDownInt2 == False)
		        UnityEngine.KeyCode previousKey = this.PreviousKey

		        System.Boolean keyDownInt3 = UnityEngine.Input.GetKeyDownInt(previousKey) //(KeyCode key)

		        if (keyDownInt3 != False)
		            UnityEngine.GameObject[] hybridModelPrefabs = this.HybridModelPrefabs
		            System.Int32 length = hybridModelPrefabs.Length
		            this._SpawnIndex = length
		        endif
                
		        return
		    endif
            
		    UnityEngine.GameObject[] hybridModelPrefabs2 = this.HybridModelPrefabs
		    System.Int32 _SpawnIndex = this._SpawnIndex
		    _SpawnIndex += 1
		endif
        

		if (this._HybridModelPrefabEntities != local2)
            goto INSN_1828FC99E
        endif
		Unity.Entities.World _World = this._World
		ProjectM.TemporaryConversionSettings temporaryConversionSettings = new ProjectM.TemporaryConversionSettings()

		temporaryConversionSettings..ctor()
		UnityEngine.GameObject[] hybridModelPrefabs3 = this.HybridModelPrefabs
		System.Int32 length2 = hybridModelPrefabs3.Length
		Unity.Entities.Entity[] local22 = new Unity.Entities.Entity[length2]
		this._HybridModelPrefabEntities = local22
		UnityEngine.GameObject[] hybridModelPrefabs4 = this.HybridModelPrefabs

		while (local2 < hybridModelPrefabs4.Length)
		    Unity.Entities.Entity[] _HybridModelPrefabEntities = this._HybridModelPrefabEntities
		    UnityEngine.GameObject local25 = hybridModelPrefabs4[_World]

		    ProjectM.HybridRagdollComponent component = local25.GetComponent<ProjectM.HybridRagdollComponent>()
		    ProjectM.RagdollDriverComponent ragdollDriver = component.RagdollDriver

		    UnityEngine.GameObject gameObject = ragdollDriver.gameObject

		    Unity.Entities.Entity entity = Unity.Entities.GameObjectConversionUtility.ConvertGameObjectHierarchy(gameObject, temporaryConversionSettings) //(GameObject root, GameObjectConversionSettings settings)
		    _World. = entity
		    local2 += 1
		    UnityEngine.GameObject[] hybridModelPrefabs5 = this.HybridModelPrefabs
		endwhile
        
		UnityEngine.GameObject[] hybridModelPrefabs6 = this.HybridModelPrefabs
		System.Int32 _SpawnIndex2 = this._SpawnIndex
		UnityEngine.GameObject gameObject2 = hybridModelPrefabs6[_SpawnIndex2]

		UnityEngine.GameObject gameObject3 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(gameObject2) //(T original)
		Unity.Entities.World _World2 = this._World

		Unity.Entities.EntityManager entityManager = _World2.EntityManager
		Unity.Entities.Entity[] _HybridModelPrefabEntities2 = this._HybridModelPrefabEntities
		System.Int32 _SpawnIndex3 = this._SpawnIndex
		Unity.Entities.Entity entity2 = _HybridModelPrefabEntities2[_SpawnIndex3]

		Unity.Entities.Entity entity3 = .Instantiate(entity2) //(Entity srcEntity)
		Unity.Entities.World _World3 = this._World

		Unity.Entities.EntityManager entityManager2 = _World3.EntityManager

		ProjectM.HybridRagdollComponent component2 = gameObject3.GetComponent<ProjectM.HybridRagdollComponent>()

		.AddComponentObject(entity3, component2) //(Entity entity, Object componentData)

		this.SetupInitialBoneTransforms(entity3) //(Entity ragdollDriverEntity)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RagdollTestSceneBootstrap
	System.Void SetupInitialBoneTransforms(Unity.Entities.Entity ragdollDriverEntity)
		Unity.Entities.World _World = this._World
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = _World.EntityManager

		ProjectM.HybridRagdollComponent componentObject = _World.GetComponentObject<ProjectM.HybridRagdollComponent>(ragdollDriverEntity) //(Entity entity)
		Unity.Entities.World _World2 = this._World
		ulong local9 = 0

		Unity.Entities.EntityManager entityManager2 = _World2.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement> buffer = _World2.GetBuffer<ProjectM.RagdollBoneEntityElement>(local9) //(Entity entity)
		UnityEngine.Animator animator = componentObject.Animator
		ulong local14 = 0

		animator.enabled = local14
		UnityEngine.Transform[] boneTransforms = componentObject.BoneTransforms
		System.Int32 length = boneTransforms.Length

		if (local4 < length)
		    UnityEngine.Transform transform = boneTransforms[local4]

		    ProjectM.RagdollBoneEntityElement item = boneTransforms.Item
		    Unity.Entities.World _World3 = this._World
		    ulong local20 = 0

		    Unity.Entities.EntityManager entityManager3 = _World3.EntityManager

		    Unity.Transforms.Translation componentData = _World3.GetComponentData<Unity.Transforms.Translation>(local20) //(Entity entity)

		    UnityEngine.Vector3 position = _World3.position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		    Unity.Entities.World _World4 = this._World
		      = single.

		    Unity.Entities.EntityManager entityManager4 = _World4.EntityManager

		    _World4.SetComponentData<Unity.Transforms.Translation>()
		    Unity.Entities.World _World5 = this._World
		    ulong local31 = 0

		    Unity.Entities.EntityManager entityManager5 = _World5.EntityManager

		    Unity.Transforms.Rotation componentData2 = _World5.GetComponentData<Unity.Transforms.Rotation>(local31) //(Entity entity)

		    UnityEngine.Quaternion rotation = _World5.rotation

		    [instruction error - managed method being called is null]
		    Unity.Entities.World _World6 = this._World

		    Unity.Entities.EntityManager entityManager6 = _World6.EntityManager

		    _World6.SetComponentData<Unity.Transforms.Rotation>()
		    local4 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RagdollTestSceneBootstrap
	System.Void OnDisable()
		Unity.Entities.World _World = this._World

		Unity.Entities.ScriptBehaviourUpdateOrder.RemoveWorldFromCurrentPlayerLoop(_World) //(World world)
		Unity.Entities.World _World2 = this._World

		_World2.Dispose()
		Unity.Entities.BlobAssetStore _BlobAssetStore = this._BlobAssetStore

		_BlobAssetStore.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Extensions.RagdollTestSceneBootstrap
	System.Void .ctor()
		this.SpawnKey = 114
		this.NextKey = 103
		this.PreviousKey = 102

		base..ctor()
		return


