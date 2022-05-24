Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.ScrollingCombatText& sct, ProjectM.ScrollingCombatTextMessage& sctServer)
		ulong local4 = 0
		ulong local7 = 0
		ulong local9 = 0

		if (sct.Spawned != local9)
		    System.Single spawnTime = sct.SpawnTime

		    if (constant12 <= spawnTime)
                goto INSN_181B4E0C5
            endif

		    .Add(local7) //(T& value)
		else
		    sct.Spawned = True
		    sct.SpawnTime = constant15
		    System.Single value = sctServer.Value
		    sct.Value = value
		endif
        
		ulong local14 = 0

		System.Boolean boolean = .TryGetSyncedEntity(local7) //(Entity& entity)

		if (boolean == False)
            goto INSN_181B4EBEA
        endif

		System.Boolean boolean2 = .TryGetSyncedEntity(local4) //(Entity& entity)

		if (boolean2 == False)
            goto INSN_181B4EBEA
        endif
		ProjectM.PrefabGUID type = sctServer.Type
		ulong local20 = 0

		[instruction error - managed method being called is null]
		System.Int32 local22 = type.GuidHash

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_181B4E15A
        endif
		ProjectM.PrefabGUID generic_Type = this.sctCollection.Generic_Type
		sctServer.Type = generic_Type

		INSN_181B4E15A:
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry
		ProjectM.PrefabGUID type2 = sctServer.Type

		System.Boolean boolean3 = .TryGet<ProjectM.UI.ManagedSCTTypeData>(type2, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean3 == False)
            goto INSN_181B4EBD2
        endif

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_181B4E1E4
        endif

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_181B4E1E4
        endif

		if (sctServer.ShowForAll == local4)
            goto INSN_181B4EC12
        endif

		INSN_181B4E1E4:
		ProjectM.PrefabGUID type3 = sctServer.Type

		[instruction error - managed method being called is null]

		if (boolean3 != False)
            goto INSN_181B4E212
        endif
		ProjectM.PrefabGUID type4 = sctServer.Type

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_181B4E21B
        endif

		INSN_181B4E212:

		INSN_181B4E21B:

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_181B4E29E
        endif
		ProjectM.PrefabGUID type5 = sctServer.Type

		[instruction error - managed method being called is null]

		if (boolean3 != False)
            goto INSN_181B4E259
        endif
		ProjectM.PrefabGUID type6 = sctServer.Type

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_181B4E29E
        endif

		INSN_181B4E259:
		ProjectM.PrefabGUID damageTaken_Type = this.sctCollection.DamageTaken_Type
		sctServer.Type = damageTaken_Type
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry2 = gameDataSystem2.ManagedDataRegistry
		ProjectM.PrefabGUID type7 = sctServer.Type

		System.Boolean boolean4 = .TryGet<ProjectM.UI.ManagedSCTTypeData>(type7, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean4 == False)
            goto INSN_181B4EBD2
        endif

		INSN_181B4E29E:

		if (constant44 != local4)
            goto INSN_181B4E586
        endif
		sct.StartTime = constant45
		Unity.Mathematics.Random random = this.random
		System.UInt32 local54 = random.state
		this.random = local54

		UnityEngine.Vector3 normalized = .normalized
		ulong local57 = 0
		System.Single single = normalized.z

		[instruction error - managed method being called is null]
		  = single.
		sct.RandomXZDirection.z = single
		  = local4.
		  = local4.
		  = single.
		  = single.
		Unity.Mathematics.Random random2 = this.random
		System.UInt32 local60 = random2.state
		this.random = local60
		sct.RandomXZForce = 
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this = this.<>4__this
		ulong local62 = 0

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>(entityManager, local62, local57) //(EntityManager entityManager, Entity entity, T& component)
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>(entityManager2, local4, local57) //(EntityManager entityManager, Entity entity, T& component)
		ulong local69 = 0
		sct.SourceDirection.z = single

		INSN_181B4E586:
		  = local4.
		  = sctServer.

		if (Math != 0)
            goto INSN_181B4E656
        endif

		if (Math != 0)
            goto INSN_181B4E656
        endif

		if (Math != 0)
            goto INSN_181B4E656
        endif
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<Unity.Transforms.Translation>(entityManager3, local4, local57) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean7 == False)
            goto INSN_181B4E656
        endif

		INSN_181B4E656:

		Unity.Mathematics.float3 float3 = .WorldToScreenPoint()
		System.Single single2 = float3.z
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this4 = this.<>4__this
		UnityEngine.Canvas _HudCanvas = <>4__this4._HudCanvas

		System.Single scaleFactor = _HudCanvas.scaleFactor
		ulong local84 = 0

		[instruction error - managed method being called is null]
		  = single2.

		System.Single single3 = StunShared.UI.UIHelper.ConvertTo2DPos(5) //(Single height)
		System.Single local87 = single3 * 0.5
		ProjectM.PrefabGUID sourceObjectType = sctServer.SourceObjectType

		System.Boolean boolean8 = .TryGetValue(sourceObjectType, local84) //(TKey key, TValue& item)

		if (boolean8 == False)
            goto INSN_181B4E811
        endif
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this5 = this.<>4__this
		ulong local91 = 0

		Unity.Entities.EntityManager entityManager4 = <>4__this5.EntityManager

		System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.ItemData>(entityManager4, local91, local84) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean9 == False)
            goto INSN_181B4E811
        endif
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this6 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem = <>4__this6._GameDataSystem
		ulong local96 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean10 = .TryGet<ProjectM.ManagedItemData>(local96, local84) //(PrefabGUID prefabGUID, T& component)

		if (boolean10 == False)
            goto INSN_181B4E811
        endif
		  = boolean10.

		System.String string = StunLocalization.Localization.Get()

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_181B4E811
        endif

		string..ctor(string) //(String source)

		INSN_181B4E811:

		[instruction error - managed method being called is null]
		  = string.
		UnityEngine.Quaternion rotation = this.cameraData.Rotation

		[instruction error - managed method being called is null]
		System.Guid overrideLocalizedText = sctServer.OverrideLocalizedText
		System.Single bloodQuality = sctServer.BloodQuality

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromGuid()

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		System.Int64 local120 = 4
		sctServer.Target = constant111
		sctServer.Target = bloodQuality
		sctServer.Target = constant111
		sctServer.Target = bloodQuality
		sctServer.Target = constant111
		sctServer.Target = bloodQuality
		sctServer.Target = constant111
		sctServer.Target = bloodQuality
		System.Int64 local121 = 5
		  = local120.
		sctServer.Target = constant113
		  = local120.
		sctServer.Target = bloodQuality
		  = local120.
		sctServer.Target = constant113
		  = local120.
		sctServer.Target = bloodQuality
		  = local120.
		sctServer.Target = constant113
		  = local120.
		sctServer.Target = bloodQuality
		  = local120.
		sctServer.Target = constant113
		sctServer.Target = bloodQuality
		  = local120.
		  = local120.
		sctServer.Target = constant114
		  = local120.
		sctServer.Target = bloodQuality
		  = local120.
		sctServer.Target = constant114
		  = local120.
		sctServer.Target = bloodQuality
		  = local120.
		sctServer.Target = constant114
		sctServer.Target = bloodQuality
		sctServer.Target = local121
		  = local120.
		sctServer.Target = local121
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this7 = this.<>4__this
		Unity.Collections.NativeList`1<Unity.Entities.Entity> sctEntryList = this.sctEntryList
		Unity.Collections.NativeList`1<Unity.Entities.Entity> sctMessagesToDestroy = this.sctMessagesToDestroy
		Unity.Collections.NativeList`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> entries = this.entries

		System.Boolean boolean11 = <>4__this7.TryMergeSCTTexts()
		sct.Value = entries

		.Add()

		.Add()
		  = local4.
		  = local4.

		if (constant124 <= sctMessagesToDestroy)
            goto INSN_181B4EBD2
        endif

		.Add()

		INSN_181B4EBD2:

		INSN_181B4EBEA:
		return

		INSN_181B4EC12:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.ScrollingCombatTextParentBinderSystem/<>c__DisplayClass13_0& displayClass)
		System.Single time = displayClass.time
		this.time = time
		Unity.Collections.NativeList`1<Unity.Entities.Entity> sctMessagesToDestroy = displayClass.sctMessagesToDestroy
		this.sctMessagesToDestroy = sctMessagesToDestroy
		ProjectM.SCTTypeCollection sctCollection = displayClass.sctCollection
		this.sctCollection = sctCollection
		ProjectM.PrefabGUID needExplosives_Type = displayClass.sctCollection.NeedExplosives_Type
		this.sctCollection.NeedExplosives_Type = needExplosives_Type
		ProjectM.PrefabGUID healing_Type = displayClass.sctCollection.Healing_Type
		this.sctCollection.Healing_Type = healing_Type
		ProjectM.PrefabGUID generic_Type = displayClass.sctCollection.Generic_Type
		this.sctCollection.Generic_Type = generic_Type
		ProjectM.PrefabGUID castFailResult_Type = displayClass.sctCollection.CastFailResult_Type
		this.sctCollection.CastFailResult_Type = castFailResult_Type
		ProjectM.PrefabGUID pvPProtectedIN_Type = displayClass.sctCollection.PvPProtectedIN_Type
		this.sctCollection.PvPProtectedIN_Type = pvPProtectedIN_Type
		  = displayClass.
		this. = time
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		this.localCharacter = localCharacter
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		this.<>4__this = constant3
		this.cameraData = castFailResult_Type
		this.cameraData = pvPProtectedIN_Type
		this.cameraData = castFailResult_Type
		this.cameraData = pvPProtectedIN_Type
		this.cameraData = castFailResult_Type
		this.cameraData = pvPProtectedIN_Type
		this.cameraData = castFailResult_Type
		this.cameraData = castFailResult_Type
		this.cameraData = pvPProtectedIN_Type
		this.cameraData = castFailResult_Type
		this.cameraData = pvPProtectedIN_Type
		this.cameraData = constant4
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.prefabMap = prefabMap
		Unity.Collections.NativeList`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> entries = displayClass.entries
		this.entries = entries
		Unity.Collections.NativeList`1<Unity.Entities.Entity> sctEntryList = displayClass.sctEntryList
		this.sctEntryList = sctEntryList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.ScrollingCombatTextParentBinderSystem/<>c__DisplayClass13_0& displayClass)
		displayClass.time = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> sctMessagesToDestroy = this.sctMessagesToDestroy
		displayClass.sctMessagesToDestroy = sctMessagesToDestroy
		ProjectM.SCTTypeCollection sctCollection = this.sctCollection
		displayClass.sctCollection = sctCollection
		ProjectM.PrefabGUID needExplosives_Type = this.sctCollection.NeedExplosives_Type
		displayClass.sctCollection.NeedExplosives_Type = needExplosives_Type
		ProjectM.PrefabGUID healing_Type = this.sctCollection.Healing_Type
		displayClass.sctCollection.Healing_Type = healing_Type
		ProjectM.PrefabGUID generic_Type = this.sctCollection.Generic_Type
		displayClass.sctCollection.Generic_Type = generic_Type
		ProjectM.PrefabGUID castFailResult_Type = this.sctCollection.CastFailResult_Type
		displayClass.sctCollection.CastFailResult_Type = castFailResult_Type
		ProjectM.PrefabGUID pvPProtectedIN_Type = this.sctCollection.PvPProtectedIN_Type
		displayClass.sctCollection.PvPProtectedIN_Type = pvPProtectedIN_Type
		  = this.
		displayClass. = constant1
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		Unity.Entities.Entity localCharacter = this.localCharacter
		displayClass.localCharacter = localCharacter
		Unity.Mathematics.Random random = this.random
		displayClass.random = random
		ProjectM.UI.ScrollingCombatTextParentBinderSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		displayClass.cameraData = castFailResult_Type
		displayClass.cameraData = pvPProtectedIN_Type
		displayClass.cameraData = castFailResult_Type
		displayClass.cameraData = pvPProtectedIN_Type
		displayClass.cameraData = castFailResult_Type
		displayClass.cameraData = pvPProtectedIN_Type
		displayClass.cameraData = castFailResult_Type
		displayClass.cameraData = castFailResult_Type
		displayClass.cameraData = pvPProtectedIN_Type
		displayClass.cameraData = castFailResult_Type
		displayClass.cameraData = pvPProtectedIN_Type
		displayClass.cameraData = constant3
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.prefabMap = prefabMap
		Unity.Collections.NativeList`1<ProjectM.UI.ScrollingCombatTextParentMapper/EntryData> entries = this.entries
		displayClass.entries = entries
		Unity.Collections.NativeList`1<Unity.Entities.Entity> sctEntryList = this.sctEntryList
		displayClass.sctEntryList = sctEntryList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .

		T t2 = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()

		.WriteBack()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_sct._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ScrollingCombatTextParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.ScrollingCombatTextParentBinderSystem componentSystem, ProjectM.UI.ScrollingCombatTextParentBinderSystem/<>c__DisplayClass13_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_0& displayClass)
		return


