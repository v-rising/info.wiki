Type: HybridEquipmentSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static ProjectM.PrefabGUID GetHeadgearEquippedPrefabGuid(ProjectM.NetworkedEntity networkedEquipmentEntity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> getDurability, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID, Unity.Entities.Entity& equipmentEntity)

		Unity.Entities.Entity syncedEntityOrNull = networkedEquipmentEntity.GetSyncedEntityOrNull()
		equipmentEntity.Index = syncedEntityOrNull

		System.Boolean boolean = getDurability.HasComponent(syncedEntityOrNull) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local8 = 0
		    ulong local9 = 0

		    [instruction error - managed method being called is null]
		else

		    System.Boolean boolean2 = getPrefabGUID.HasComponent()

		    if (boolean2 == False)
		    else

		        ProjectM.PrefabGUID item2 = getPrefabGUID.Item
		    endif
            
		    return item2



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static ProjectM.PrefabGUID GetEquippedPrefabGuid(ProjectM.NetworkedEntity networkedEquipmentEntity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> getDurability, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID)

		Unity.Entities.Entity syncedEntityOrNull = networkedEquipmentEntity.GetSyncedEntityOrNull()

		System.Boolean boolean = getDurability.HasComponent(syncedEntityOrNull) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local7 = 0
		    ulong local8 = 0

		    [instruction error - managed method being called is null]
		else

		    System.Boolean boolean2 = getPrefabGUID.HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean2 == False)
		    else

		        ProjectM.PrefabGUID item2 = getPrefabGUID.Item
		    endif
            
		    return item2



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static System.Boolean CheckEquipment(Unity.Entities.Entity entity, ProjectM.NetworkedEntity slotEntity, ProjectM.PrefabGUID& currentSlotId, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> getDurability, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID, Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange> attachmentChanges, ProjectM.PrefabGUID defaultEquipmentPrefabGUID)
		ulong local7 = 0
		  = local7.
		System.Int32 version = slotEntity._Entity.Version

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		System.Boolean boolean = .HasComponent(syncedEntityOrNull) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local14 = 0
		    ulong local15 = 0

		    [instruction error - managed method being called is null]
		else

		    System.Boolean boolean2 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean2 == False)
		    else

		        ProjectM.PrefabGUID item2 = .Item
		    endif
            
		    System.Int32 local19 = item2.GuidHash
		endif
        
		ulong local20 = 0

		[instruction error - managed method being called is null]
		System.Int32 local22 = item2.GuidHash

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182D5B41F
        endif

		INSN_182D5B41F:

		ProjectM.AttachmentKey attachmentKey = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.CustomizationCategoryEnum customizationCategory = attachmentKey.CustomizationCategory

		ProjectM.AttachmentKey attachmentKey2 = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.CustomizationCategoryEnum customizationCategory2 = attachmentKey2.CustomizationCategory

		customizationCategory2.Add()
		currentSlotId.GuidHash = local19
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static System.Boolean CheckEquipmentHead(Unity.Entities.Entity entity, ProjectM.NetworkedEntity slotEntity, ProjectM.PrefabGUID& currentSlotId, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> getDurability, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID, Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange> attachmentChanges, Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/HeadgearToggleChange> headgearToggleChanges, Unity.Entities.Entity hybridModelGameplayEntity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.HeadgearToggleData> getHeadgearToggleData)
		ulong local9 = 0
		ulong local10 = 0
		  = local9.
		System.Int32 version = slotEntity._Entity.Version

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		System.Boolean boolean = .HasComponent(syncedEntityOrNull) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local18 = 0
		    ulong local19 = 0

		    [instruction error - managed method being called is null]
		else

		    System.Boolean boolean2 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean2 == False)
		    else

		        ProjectM.PrefabGUID item2 = .Item
		    endif
            
		    System.Int32 local22 = item2.GuidHash
		endif
        

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_182D5B0A6
        endif

		INSN_182D5B0A6:

		System.Boolean boolean3 = local10.HasComponent(syncedEntityOrNull) //(Entity entity)

		if (boolean3 == False)
            goto INSN_182D5B11D
        endif

		T item3 = local10.Item
		System.Boolean local26 = constant31 == 0
		System.Boolean local27 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x71}" == 0
		System.Boolean local28 =  == 0

		INSN_182D5B11D:
		ulong local29 = 0

		local10.Add()
		ulong local30 = 0

		local10.Add()

		local10.Add()

		local10.Add()

		ProjectM.AttachmentKey attachmentKey = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.CustomizationCategoryEnum customizationCategory = attachmentKey.CustomizationCategory

		ProjectM.AttachmentKey attachmentKey2 = ProjectM.AttachmentKey.CreateEquipmentKey()
		ProjectM.CustomizationCategoryEnum customizationCategory2 = attachmentKey2.CustomizationCategory

		customizationCategory2.Add()
		currentSlotId.GuidHash = local22
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static System.Void CheckCustomization(Unity.Entities.Entity entity, ProjectM.CustomizationCategoryEnum category, System.Int32 newIndex, System.Int32& currentIndex, Unity.Collections.NativeList`1<ProjectM.Hybrid.HybridEquipmentSystem/AttachmentChange> attachmentChanges)
		ulong local5 = 0

		if (newIndex != constant4)

		    ProjectM.AttachmentKey attachmentKey = ProjectM.AttachmentKey.CreateCustomizationKey()
		    ProjectM.CustomizationCategoryEnum customizationCategory = attachmentKey.CustomizationCategory

		    ProjectM.AttachmentKey attachmentKey2 = ProjectM.AttachmentKey.CreateCustomizationKey()
		    ProjectM.CustomizationCategoryEnum customizationCategory2 = attachmentKey2.CustomizationCategory

		    .Add()
		    currentIndex.m_value = newIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 96 = 96
		ulong local7 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		else
		    ulong local13 = 0
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Hybrid.HybridModelUser>(local13) //(Entity entity)

		if (boolean2 == False)
            goto INSN_182D5BF67
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		ProjectM.Hybrid.HybridModelUser componentData = .GetComponentData<ProjectM.Hybrid.HybridModelUser>()
		System.Single timeSinceLastSeen = componentData.TimeSinceLastSeen

		INSN_182D5BF67:
		ulong local22 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local23 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Shared.Durability>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.HeadgearToggleData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.HeadgearToggleData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local45 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182D5C0CD
        endif
		 += 8

		INSN_182D5C0CD:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local51 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant71 != 0)
            goto INSN_182D5CE1C
        endif

		if (local51 == 0)
            goto INSN_182D5C153
        endif
		System.UInt32 local53 = local51 - 1

		INSN_182D5C153:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]
		System.Int32 96 = 96

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local59 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182D5C1CF
        endif
		 += 8

		INSN_182D5C1CF:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant88 != 0)
            goto INSN_182D5CE27
        endif

		.WriteToDisplayClass()
		ulong local66 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182D5C9CD
        endif

		T item = .Item
		  = .

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.HybridEquipmentUser componentObject = .GetComponentObject<ProjectM.HybridEquipmentUser>()
		ulong local73 = 0

		System.Boolean boolean3 = ProjectM.AttachmentKey.op_Inequality()

		if (boolean3 == False)
            goto INSN_182D5C346
        endif

		componentObject.RemoveAttachment()

		INSN_182D5C346:

		System.Boolean boolean4 = ProjectM.AttachmentKey.op_Inequality()

		if (boolean4 == False)
            goto INSN_182D5C9A8
        endif
		ulong local80 = 0

		if (constant106 != 0)
            goto INSN_182D5C83E
        endif

		if (constant106 > 7)
            goto INSN_182D5CF3E
        endif
		 += constant112
		ProjectM.ColorCollection skinColorCollection = componentObject.SkinColorCollection
		ulong local83 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(skinColorCollection, local83) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_182D5C90E
        endif
		ProjectM.ColorCollection skinColorCollection2 = componentObject.SkinColorCollection
		UnityEngine.Color[] colors = skinColorCollection2.Colors

		if (constant121 >= colors.Length)
            goto INSN_182D5C90E
        endif

		componentObject.SetSkinColor()
		ProjectM.FeaturesCollection faceCollection = componentObject.FaceCollection
		ulong local90 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(faceCollection, local90) //(Object x, Object y)

		if (boolean6 == False)
            goto INSN_182D5C90E
        endif
		ProjectM.FeaturesCollection faceCollection2 = componentObject.FaceCollection
		ProjectM.Feature[] entries = faceCollection2.Entries
		System.Int32 length2 = entries.Length

		if (constant130 >= length2)
            goto INSN_182D5C90E
        endif
		ProjectM.Feature feature = entries[]
		UnityEngine.GameObject prefab = feature.Prefab
		ProjectM.ColorCollection eyeColorCollection = componentObject.EyeColorCollection
		ulong local99 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(eyeColorCollection, local99) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_182D5C90E
        endif
		ProjectM.ColorCollection eyeColorCollection2 = componentObject.EyeColorCollection
		UnityEngine.Color[] colors2 = eyeColorCollection2.Colors

		if (constant142 >= colors2.Length)
            goto INSN_182D5C90E
        endif

		componentObject.SetEyeColor()
		ProjectM.FeaturesCollection hairCollection = componentObject.HairCollection
		ulong local106 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Inequality(hairCollection, local106) //(Object x, Object y)

		if (boolean8 == False)
            goto INSN_182D5C90E
        endif
		ProjectM.FeaturesCollection hairCollection2 = componentObject.HairCollection
		ProjectM.Feature[] entries2 = hairCollection2.Entries
		System.Int32 length3 = entries2.Length

		if (constant151 >= length3)
            goto INSN_182D5C90E
        endif
		ProjectM.Feature feature2 = entries2[]
		UnityEngine.GameObject prefab2 = feature2.Prefab
		ProjectM.ColorCollection hairColorCollection = componentObject.HairColorCollection
		ulong local115 = 0

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality(hairColorCollection, local115) //(Object x, Object y)

		if (boolean9 == False)
            goto INSN_182D5C90E
        endif
		ProjectM.ColorCollection hairColorCollection2 = componentObject.HairColorCollection
		UnityEngine.Color[] colors3 = hairColorCollection2.Colors

		if (constant163 >= colors3.Length)
            goto INSN_182D5C90E
        endif

		componentObject.SetHairColor()
		ProjectM.FeaturesCollection featureCollection = componentObject.FeatureCollection
		ulong local122 = 0

		System.Boolean boolean10 = UnityEngine.Object.op_Inequality(featureCollection, local122) //(Object x, Object y)

		if (boolean10 == False)
            goto INSN_182D5C90E
        endif
		ProjectM.FeaturesCollection featureCollection2 = componentObject.FeatureCollection
		ProjectM.Feature[] entries3 = featureCollection2.Entries
		System.Int32 length4 = entries3.Length

		if (constant172 >= length4)
            goto INSN_182D5C90E
        endif
		ProjectM.Feature feature3 = entries3[]
		UnityEngine.GameObject prefab3 = feature3.Prefab
		ProjectM.FeaturesCollection accessoryCollection = componentObject.AccessoryCollection
		ulong local131 = 0

		System.Boolean boolean11 = UnityEngine.Object.op_Inequality(accessoryCollection, local131) //(Object x, Object y)

		if (boolean11 == False)
            goto INSN_182D5C90E
        endif
		ProjectM.FeaturesCollection accessoryCollection2 = componentObject.AccessoryCollection
		ProjectM.Feature[] entries4 = accessoryCollection2.Entries
		System.Int32 length5 = entries4.Length

		if (constant184 >= length5)
            goto INSN_182D5C90E
        endif
		ProjectM.Feature feature4 = entries4[]
		UnityEngine.GameObject prefab4 = feature4.Prefab

		INSN_182D5C83E:

		[instruction error - managed method being called is null]

		if (entries4 == 0)
            goto INSN_182D5C907
        endif
		ProjectM.Feature local140 = entries4[19]

		Unity.Entities.Entity item2 = .Item

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean12 = .HasComponent<ProjectM.HybridEquipment>(item2) //(Entity entity)

		if (boolean12 == False)
            goto INSN_182D5C907
        endif

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.HybridEquipment componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.HybridEquipment>(entityManager5, item2) //(EntityManager manager, Entity entity)

		if (componentObject.FemaleVampire == prefab4)
            goto INSN_182D5C8FA
        endif

		INSN_182D5C8FA:
		UnityEngine.GameObject malePrefab = componentData2.MalePrefab

		INSN_182D5C907:

		INSN_182D5C90E:

		[instruction error - managed method being called is null]
		ulong local152 = 0

		System.Boolean boolean13 = UnityEngine.Object.op_Inequality(malePrefab, local152) //(Object x, Object y)

		if (boolean13 == False)
            goto INSN_182D5C9A8
        endif

		System.Boolean boolean14 = malePrefab.TryGetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		if (boolean14 == False)
            goto INSN_182D5C9A8
        endif

		componentObject.AddAttachment()

		INSN_182D5C9A8:
		accessoryCollection += 1

		System.Int32 length6 = .Length

		INSN_182D5C9CD:
		ulong local158 = 0

		System.Int32 length7 = .Length

		if (length7 <= 0)
            goto INSN_182D5CDC8
        endif

		T item3 = .Item

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		ProjectM.HybridEquipmentUser componentObject2 = .GetComponentObject<ProjectM.HybridEquipmentUser>()

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		System.Boolean boolean15 = .HasComponent<ProjectM.CustomizationFeatures>()

		if (boolean15 == False)
            goto INSN_182D5CD9C
        endif

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		ProjectM.CustomizationFeatures componentData3 = .GetComponentData<ProjectM.CustomizationFeatures>()

		if (constant228 == 0)
            goto INSN_182D5CC21
        endif

		if (constant228 == 0)
            goto INSN_182D5CBBA
        endif

		if (constant228 == 0)
            goto INSN_182D5CB53
        endif

		if (constant228 != 1)
            goto INSN_182D5CC86
        endif
		ProjectM.FeaturesCollection faceCollection3 = componentObject2.FaceCollection
		ProjectM.Feature[] entries5 = faceCollection3.Entries
		System.Int32 length8 = entries5.Length

		if (componentData3 >= length8)
            goto INSN_182D5CC86
        endif
		ProjectM.Feature feature5 = entries5[componentData3]

		INSN_182D5CB53:
		ProjectM.FeaturesCollection accessoryCollection3 = componentObject2.AccessoryCollection
		ProjectM.Feature[] entries6 = accessoryCollection3.Entries
		System.Int32 length9 = entries6.Length

		if (faceCollection3 >= length9)
            goto INSN_182D5CC86
        endif
		ProjectM.Feature feature6 = entries6[faceCollection3]

		INSN_182D5CBBA:
		ProjectM.FeaturesCollection featureCollection3 = componentObject2.FeatureCollection
		ProjectM.Feature[] entries7 = featureCollection3.Entries
		System.Int32 length10 = entries7.Length

		if (faceCollection3 >= length10)
            goto INSN_182D5CC86
        endif
		ProjectM.Feature feature7 = entries7[faceCollection3]

		INSN_182D5CC21:
		ProjectM.FeaturesCollection hairCollection3 = componentObject2.HairCollection
		ProjectM.Feature[] entries8 = hairCollection3.Entries
		System.Int32 length11 = entries8.Length

		if (featureCollection3 >= length11)
            goto INSN_182D5CC86
        endif
		ProjectM.Feature feature8 = entries8[featureCollection3]
		System.Int64 local193 = 4
		UnityEngine.GameObject prefab5 = feature8.Prefab

		INSN_182D5CC86:

		if (constant255 != 0)
            goto INSN_182D5CCE6
        endif
		ulong local196 = 0

		System.Boolean boolean16 = UnityEngine.Object.op_Inequality(prefab5, local196) //(Object x, Object y)

		if (boolean16 == False)
            goto INSN_182D5CD9C
        endif

		componentObject2.RemoveAttachmentsOfType()

		INSN_182D5CCE6:

		if ( == 4)
            goto INSN_182D5CCFD
        endif

		if (componentObject2._CurrentAttached != 0)
            goto INSN_182D5CCFD
        endif

		INSN_182D5CCFD:
		ulong local200 = 0

		System.Boolean boolean17 = UnityEngine.Object.op_Inequality(prefab5, local200) //(Object x, Object y)

		if (boolean17 == False)
            goto INSN_182D5CD9C
        endif

		System.Boolean boolean18 = componentObject2.HasAttachmentOfType()

		if (boolean18 != False)
            goto INSN_182D5CD9C
        endif

		[instruction error - managed method being called is null]

		ProjectM.AttachmentKey attachmentKey = ProjectM.AttachmentKey.CreateCustomizationKey(local73, local193) //(CustomizationCategoryEnum categoryEnum, Int32 customizationIndex)
		ProjectM.CustomizationCategoryEnum customizationCategory = attachmentKey.CustomizationCategory

		ProjectM.Hybrid.HybridEquipmentComponent component = prefab5.GetComponent<ProjectM.Hybrid.HybridEquipmentComponent>()

		componentObject2.AddAttachment(local23, component, boolean18) //(AttachmentKey attachmentKey, HybridEquipmentComponent prefab, Boolean isLocalPlayer)

		INSN_182D5CD9C:
		local158 += 1

		System.Int32 length12 = .Length

		INSN_182D5CDC8:

		.Dispose()

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_182D5CE1C:

		INSN_182D5CE27:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCurrentEquipment>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridDefaultEquipment>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant37
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant47 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant47' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local22[0] = entityQueryDesc2
		System.Int64 local25 = 2
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCurrentCustomization>()
		local26[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local26[1] = componentType5
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant69
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local32 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local32, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Hybrid.HybridEquipmentSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 constant79 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant79' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local39 = 1
		Unity.Entities.ComponentType[] local40 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local40[0] = componentType6

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_2 = constant88
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCurrentEquipment>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridDefaultEquipment>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.HybridCurrentCustomization>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModel>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000002E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridEquipmentSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000037$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


