Type: HybridModelSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Int32 GetActiveModelCount()
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = this._EntityToGameObject

		System.Int32 count = _EntityToGameObject.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> GetEntityToGameObjectMap()
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = this._EntityToGameObject
		return _EntityToGameObject



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void OnCreate()
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject>()

		dictionary..ctor(128) //(Int32 capacity)
		this._EntityToGameObject = dictionary
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.Exclude<ProjectM.Hybrid.UseHybridModel>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelUser>()
		local2[1] = componentType2

		[instruction error - managed method being called is null]
		this._RemoveModelQuery = constant31
		Unity.Entities.EntityQueryDesc[] local6 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.UseHybridModel>()
		local7[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelUser>()
		local7[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local7[2] = componentType5
		System.Int32 16 = 16

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(16, local7) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184ACA844
            endif
		endif
        
		local6[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._RemoveDisabledModelQuery = constant51
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.UpdateHybridModel>()
		local14[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelUser>()
		local14[1] = componentType7

		[instruction error - managed method being called is null]
		this._UpdateModelQuery = constant60
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.UseHybridModel>()
		local18[0] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelUser>()
		local18[1] = componentType9

		[instruction error - managed method being called is null]
		this._InstantiatedModels = constant68

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem

		ProjectM.ColorCollection colorCollection = UnityEngine.Resources.Load<ProjectM.ColorCollection>("EyeColors") //(String path)
		this._EyeColorCollection = colorCollection
		UnityEngine.Transform _ModelParent = this._ModelParent
		ulong local28 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_ModelParent, local28) //(Object x, Object y)

		if (boolean == False)
            goto INSN_184ACA7DE
        endif
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("Models") //(String name)

		UnityEngine.Object.DontDestroyOnLoad(gameObject) //(Object target)

		UnityEngine.Transform transform = gameObject.transform
		this._ModelParent = transform

		INSN_184ACA7DE:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void OnDestroy()
		UnityEngine.Transform _ModelParent = this._ModelParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_ModelParent, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform _ModelParent2 = this._ModelParent

		    UnityEngine.GameObject gameObject = _ModelParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 96 = 96

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.
		else
		    ulong local11 = 0
		endif
        
		ProjectM.FeaturesCollection _GenderCollection = this._GenderCollection
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_GenderCollection, local14) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_184ACAB7E
        endif

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()

		ProjectM.ManagedDataRegistry managedDataRegistry = existingSystem.ManagedDataRegistry
		ProjectM.PrefabGUID genderCollectionGUID = this.GenderCollectionGUID

		System.Boolean boolean3 = .TryGet<ProjectM.FeatureCollectionComponent>(genderCollectionGUID, local2) //(PrefabGUID prefabGUID, T& component)

		if (boolean3 == False)
            goto INSN_184ACAB7E
        endif
		  = local2.
		this._GenderCollection = local2

		INSN_184ACAB7E:

		if (this._ForceReInstantiateOfAllModels == local2)
            goto INSN_184ACABA5
        endif
		Unity.Entities.EntityQuery _InstantiatedModels = this._InstantiatedModels

		this.RemoveModels(_InstantiatedModels) //(EntityQuery query)
		this._ForceReInstantiateOfAllModels = local2

		INSN_184ACABA5:

		this.UpdateModels()

		this.AddModels(local2) //(float3 localUserPosition)
		Unity.Entities.EntityQuery _RemoveModelQuery = this._RemoveModelQuery

		this.RemoveModels(_RemoveModelQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _RemoveDisabledModelQuery = this._RemoveDisabledModelQuery

		this.RemoveModels(_RemoveDisabledModelQuery) //(EntityQuery query)
		ulong local31 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 96 = 96

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CheckHiddenModels_entityQuery = this.<>CheckHiddenModels_entityQuery
		ulong local41 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_184ACACA1
        endif
		 += 8

		INSN_184ACACA1:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CheckHiddenModels_profilerMarker = this.<>CheckHiddenModels_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels>()
		ulong local46 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (managedDataRegistry != 0)
            goto INSN_184ACAD90
        endif

		.WriteToDisplayClass()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_184ACAD68
        endif

		Unity.Entities.Entity item = .Item

		.RemoveModel(item) //(Entity entity)
		local46 += 1

		System.Int32 length2 = .Length

		INSN_184ACAD68:

		.Dispose()
		return

		INSN_184ACAD90:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void UpdateGenderCollection()
		ulong local1 = 0
		ProjectM.FeaturesCollection _GenderCollection = this._GenderCollection
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_GenderCollection, local4) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.World world = base.World

		    ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()

		    ProjectM.ManagedDataRegistry managedDataRegistry = existingSystem.ManagedDataRegistry
		    ProjectM.PrefabGUID genderCollectionGUID = this.GenderCollectionGUID

		    System.Boolean boolean2 = .TryGet<ProjectM.FeatureCollectionComponent>(genderCollectionGUID, local1) //(PrefabGUID prefabGUID, T& component)

		    if (boolean2 != False)
		          = local1.
		        this._GenderCollection = local1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void UpdateModels()
		ulong local2 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		    Unity.Entities.EntityQuery _UpdateModelQuery = this._UpdateModelQuery

		    this.RemoveModels(_UpdateModelQuery) //(EntityQuery query)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    .RemoveComponent<ProjectM.Hybrid.UpdateHybridModel>()
		    throw new System.MissingMethodException()

		    if (constant15 != 0)
                goto INSN_184ACB782
            endif
		endif
        
		return

		INSN_184ACB782:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void AddModels(Unity.Mathematics.float3 localUserPosition)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 88 = 88
		System.Single single = localUserPosition.z
		ulong local8 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindClosestModelToSpawn_entityQuery = this.<>FindClosestModelToSpawn_entityQuery
		ulong local15 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindClosestModelToSpawn_profilerMarker = this.<>FindClosestModelToSpawn_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn>()
		ulong local20 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant34 != 0)
            goto INSN_184AC9467
        endif

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]

		if (<>c__DisplayClass_FindClosestModelToSpawn != 0)
            goto INSN_184AC943B
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.Hybrid.UseHybridModel componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.Hybrid.UseHybridModel>(entityManager, local8) //(EntityManager manager, Entity entity)

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.CustomizationFeatures>(local8) //(Entity entity)

		if (boolean == False)
            goto INSN_184AC8E5A
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.CustomizationFeatures componentData2 = .GetComponentData<ProjectM.CustomizationFeatures>(local8) //(Entity entity)
		ulong local33 = 0
		ulong local34 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_184AC8E5A
        endif
		  = local34.

		if (componentData2 >= local33)
            goto INSN_184AC8E5A
        endif
		UnityEngine.GameObject[] prefabs = componentData.Prefabs
		  = componentData2.
		prefabs[0] = componentData2

		INSN_184AC8E5A:

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		ProjectM.Hybrid.HybridModelSeed componentData3 = .GetComponentData<ProjectM.Hybrid.HybridModelSeed>(local8) //(Entity entity)
		UnityEngine.GameObject override = componentData.Override
		ulong local42 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(override, local42) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_184AC8F46
        endif
		UnityEngine.GameObject[] prefabs2 = componentData.Prefabs

		if (prefabs2.Length <= 1)
            goto INSN_184AC8F09
        endif

		UnityEngine.Random.InitState()
		UnityEngine.GameObject[] prefabs3 = componentData.Prefabs
		System.Int32 length = prefabs3.Length
		ulong local49 = 0

		[instruction error - managed method being called is null]
		UnityEngine.GameObject[] prefabs4 = componentData.Prefabs

		INSN_184AC8F09:
		System.Int32 length2 = prefabs4.Length
		System.Int32 local52 = length2 - 1
		UnityEngine.GameObject gameObject = prefabs4[prefabs3]

		INSN_184AC8F46:

		UnityEngine.Random.InitState()

		if (componentData.UseSkinColorCollection == False)
            goto INSN_184AC907D
        endif
		ProjectM.NPCServantSkinColorCollection skinColorCollection = componentData.SkinColorCollection
		ulong local58 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(skinColorCollection, local58) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_184AC907D
        endif
		ProjectM.NPCServantSkinColorCollection skinColorCollection2 = componentData.SkinColorCollection
		ProjectM.ServantSkinColor[] skinColors = skinColorCollection2.SkinColors
		System.Int32 length3 = skinColors.Length

		if (length3 <= 1)
            goto INSN_184AC8FDA
        endif
		ulong local64 = 0

		[instruction error - managed method being called is null]
		ProjectM.NPCServantSkinColorCollection skinColorCollection3 = componentData.SkinColorCollection

		INSN_184AC8FDA:
		ProjectM.ServantSkinColor[] skinColors2 = skinColorCollection3.SkinColors
		System.Int32 length4 = skinColors2.Length
		System.Int32 local68 = length4 - 1
		ProjectM.ServantSkinColor servantSkinColor = skinColors2[skinColors]
		ProjectM.ServantColor[] possibleHairColors = servantSkinColor.PossibleHairColors
		System.Int32 length5 = possibleHairColors.Length

		if (length5 <= 1)
            goto INSN_184AC905B
        endif
		ulong local73 = 0

		[instruction error - managed method being called is null]
		System.Int32 length6 = possibleHairColors.Length

		INSN_184AC905B:

		INSN_184AC907D:

		System.Boolean boolean5 = .HasSingleton<ProjectM.Network.LocalCharacter>()

		if (boolean5 == False)
            goto INSN_184AC90A3
        endif

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		INSN_184AC90A3:

		UnityEngine.GameObject gameObject2 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>()
		System.Byte _ClothQualityFlag = UnityEngine.Rendering.HighDefinition.VisionManager._ClothQualityFlag

		[instruction error - managed method being called is null]

		ProjectM.Hybrid.HybridModelSystem.ProcessInstanceClothSettings()
		throw new System.NullReferenceException()

		Unity.Entities.Entity entity = .CreateHybridEntity()

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		System.Boolean boolean6 = .AddComponentData<ProjectM.Hybrid.HybridModelUser>()

		if ( == 0)
            goto INSN_184AC943B
        endif

		System.Boolean boolean7 = gameObject2.TryGetComponent<ProjectM.Hybrid.HybridModelRendererComponent>(local2) //(T& component)

		if (boolean7 == False)
            goto INSN_184AC943B
        endif
		ProjectM.NPCServantSkinColorCollection skinColorCollection4 = componentData.SkinColorCollection
		ProjectM.ServantSkinColor[] skinColors3 = skinColorCollection4.SkinColors
		ProjectM.ServantSkinColor servantSkinColor2 = skinColors3[skinColors]
		ProjectM.ServantColor[] possibleHairColors2 = servantSkinColor2.PossibleHairColors
		ProjectM.ServantColor servantColor = possibleHairColors2[skinColors]

		UnityEngine.Color black = UnityEngine.Color.black

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		System.Boolean boolean8 = .HasComponent<ProjectM.NPCServantColorIndex>(local8) //(Entity entity)

		if (boolean8 != False)
            goto INSN_184AC929E
        endif
		ProjectM.ServantColor skinColor = servantSkinColor2.SkinColor

		INSN_184AC929E:

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		ProjectM.NPCServantColorIndex componentData4 = .GetComponentData<ProjectM.NPCServantColorIndex>(local8) //(Entity entity)
		  = local8.

		if (componentData4 >= GetComponentData)
            goto INSN_184AC9314
        endif
		componentData4 += componentData4

		INSN_184AC9314:

		[instruction error - managed method being called is null]

		System.Single single2 = Unity.Mathematics.math.max()

		System.Single single3 = Unity.Mathematics.math.max()

		[instruction error - managed method being called is null]
		ProjectM.ServantColor skinColor2 = servantSkinColor2.SkinColor
		UnityEngine.Color servantUnitColor = skinColor2.ServantUnitColor
		UnityEngine.Color servantUnitColor2 = servantColor.ServantUnitColor
		ProjectM.Hybrid.NPCCustomizationColors nPCCustomizationColors = new ProjectM.Hybrid.NPCCustomizationColors()

		nPCCustomizationColors..ctor()
		nPCCustomizationColors.SkinColor = servantUnitColor
		nPCCustomizationColors.HairColor = servantUnitColor2
		nPCCustomizationColors.EyeColor = local106

		UnityEngine.Color black2 = UnityEngine.Color.black
		nPCCustomizationColors.ExtraColor = constant145
		local2 += 104
		local2.m_value = nPCCustomizationColors

		local2.UpdateNPCCustomizationColors()

		INSN_184AC943B:
		return
		throw new System.NullReferenceException()

		INSN_184AC9467:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	static System.Void ProcessInstanceClothSettings(UnityEngine.GameObject instance, System.Byte globalClothQualityFlag, System.Boolean isLocalCharacter)

		MagicaCloth.MagicaQualitySettingsComponent component = instance.GetComponent<MagicaCloth.MagicaQualitySettingsComponent>()
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local5) //(Object x, Object y)

		if (boolean == False)
		    MagicaCloth.MagicaQualitySettingsComponent/MagicaQualitySetting[] magicaQualitySettings = component.MagicaQualitySettings
		    ulong local8 = 0
		    System.Int32 length = magicaQualitySettings.Length

		    if (local8 < length)
		        MagicaCloth.MagicaQualitySettingsComponent/MagicaQualitySetting magicaQualitySetting = magicaQualitySettings[local8]
		        MagicaCloth.CoreComponent magicaComponent = magicaQualitySetting.MagicaComponent
		        ulong local13 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(magicaComponent, local13) //(Object x, Object y)

		        if (boolean2 == False)
		            MagicaCloth.MagicaQualityLevelLocalPlayer qualityLevelLocalPlayer = magicaQualitySetting.QualityLevelLocalPlayer

		            if (qualityLevelLocalPlayer != 1)

		                if (qualityLevelLocalPlayer == constant22)
		                else
		                endif
                        
		                boolean2 = isLocalCharacter

		                if (boolean2 == False)
                            goto INSN_184ACAEFB
                        endif
		                ulong local16 = 0

		                INSN_184ACAEFB:

		                if (local16 == 0)
                            goto INSN_184ACAF0A
                        endif
		            endif
                    

		            INSN_184ACAF0A:
		            MagicaCloth.CoreComponent magicaComponent2 = magicaQualitySetting.MagicaComponent

		            magicaComponent2.enabled = local8
		        endif
                
		        local8 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	Unity.Entities.Entity CreateHybridEntity(Unity.Entities.Entity forEntity, UnityEngine.GameObject go, System.Int32 modelIndex)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int32 2 = 2
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local9[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelAnimData>()
		ulong local12 = 0
		local9[1] = componentType2

		Unity.Entities.Entity entity = .CreateEntity(local9) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		this.SetComponentData<ProjectM.Hybrid.HybridModel>(entity, local12) //(Entity entity, T componentData)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		ulong local24 = 0
		System.Single single2 = forward2.z

		[instruction error - managed method being called is null]
		  = single2.

		this.SetComponentData<ProjectM.Hybrid.HybridModelAnimData>(entity, local24) //(Entity entity, T componentData)

		ProjectM.Hybrid.IHybridComponent[] components = go.GetComponents<ProjectM.Hybrid.IHybridComponent>()
		System.Int32 length = components.Length

		if (local5 < length)
		    ProjectM.Hybrid.IHybridComponent iHybridComponent = components[local5]

		    Unity.Entities.World world = base.World

		    if (local5 < local31)
		        local5 += local5
		        local5 += 1
		    endif
            
		      = world.
		    local5 += 1
		    local5 += local5
		    world += constant24
		endif
        
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void RemoveModels(Unity.Entities.EntityQuery query)
		ulong local3 = 0

		System.Boolean isEmpty = query.IsEmpty

		if (isEmpty == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    while (local3 < )

		        this.RemoveModel()
		        local3 += 1
		    endwhile
            
		    throw new System.MissingMethodException()

		    if (local10 != 0)
                goto INSN_184ACB199
            endif
		endif
        
		return

		INSN_184ACB199:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void RemoveModel(Unity.Entities.Entity entity)
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = this._EntityToGameObject

		System.Boolean boolean = _EntityToGameObject.TryGetValue(entity, local2) //(TKey key, TValue& value)

		if (boolean != False)

		    UnityEngine.Object.Destroy(local2) //(Object obj)
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject2 = this._EntityToGameObject

		    System.Boolean boolean2 = _EntityToGameObject2.Remove(entity) //(TKey key)
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Hybrid.HybridModelUser>(entityManager, entity, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean3 == False)
            goto INSN_184ACB0B4
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.DestroyEntity(local3) //(Entity entity)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean4 = .RemoveComponent<ProjectM.Hybrid.HybridModelUser>(entity) //(Entity entity)

		INSN_184ACB0B4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void DumpInfo()
		ulong local2 = 0
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = this._EntityToGameObject

		System.Collections.Generic.Dictionary`2/ValueCollection<Unity.Entities.Entity,UnityEngine.GameObject> values = _EntityToGameObject.Values

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("HybridModelSystem Dump") //(String value)

		System.Int32 count = values.Count

		System.String string = System.String.Format("Active models: {0}", count) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string) //(String value)
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject2 = this._EntityToGameObject

		System.Collections.Generic.Dictionary`2/KeyCollection<Unity.Entities.Entity,UnityEngine.GameObject> keys = _EntityToGameObject2.Keys

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.
		else
		    ulong local23 = 0
		endif
        

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_184AC9D80
        endif
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject3 = this._EntityToGameObject

		UnityEngine.GameObject item = _EntityToGameObject3.Item

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData2.

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Hideable>(entityManager3, local3, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean3 == False)
            goto INSN_184AC9CA0
        endif
		System.Boolean local35 =  == 0

		INSN_184AC9CA0:
		ulong local36 = 0

		System.String string2 = System.String.Format("    {0}     visible: {1} distanceTo: {2}", item, boolean3, local37) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string2) //(String value)

		INSN_184AC9D80:

		.Dispose()

		if (local41 != 0)
            goto INSN_184AC9E36
        endif

		System.String string3 = stringBuilder.ToString()

		UnityEngine.Debug.Log(string3) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184AC9E36:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelUser>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hideable>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CheckHiddenModels_entityQuery = constant38
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_CheckHiddenModels.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		ulong local20 = 0
		System.Int32 constant48 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CheckHiddenModels", {'constant48' (constant value of type System.UInt16)}, local18, local20) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CheckHiddenModels_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.Hybrid.HybridModelSystem.<>GetEntityQuery_ForFindClosestModelToSpawn_From()
		this.<>FindClosestModelToSpawn_entityQuery = constant50
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local26 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local26, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant60 = 1
		ulong local30 = 0
		ulong local31 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindClosestModelToSpawn", {'constant60' (constant value of type System.UInt16)}, local30, local31) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindClosestModelToSpawn_profilerMarker = intPtr2
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local33 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local33[0] = componentType4

		[instruction error - managed method being called is null]
		System.Int32 1 = 1
		this._SingletonEntityQuery_LocalUser_49 = constant67
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local36[0] = componentType5

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_50 = constant75
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCheckHiddenModels_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hideable>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindClosestModelToSpawn_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.UseHybridModel>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelUser>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	static System.Void Initialize$<>c__DisplayClass_CheckHiddenModels_RunWithoutJobSystem_0000261F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem
	static System.Void Initialize$<>c__DisplayClass_FindClosestModelToSpawn_RunWithoutJobSystem_00002628$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


