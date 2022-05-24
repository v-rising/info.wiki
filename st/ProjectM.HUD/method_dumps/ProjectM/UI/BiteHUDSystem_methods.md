Type: BiteHUDSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		ulong local4 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.CollisionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem3

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerDebugSettings = constant22

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._DayNightCycle = constant25

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._ServerTime = constant28

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor4 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant31
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local6 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.BiteParent biteParent = _UIDataSystem.UI.BiteParent
		ulong local14 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(biteParent, local14) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.BiteParent biteParent2 = _UIDataSystem2.UI.BiteParent

		    if (this._InitializedUI == local6)
		        this._InitializedUI = True

		        Unity.Entities.World world = base.World

		        ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		        ProjectM.UI.FakeTooltip tooltip = biteParent2.Tooltip

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		        tooltip.InitializeTooltip(entityManager, existingSystem, _PrefabCollectionSystem, local6) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem, AdditionalTooltipSetting additionalTooltipSetting)
		    endif
            

		    if ( == local6)
                goto INSN_18072EE14
            endif

		    T value = .Value

		    INSN_18072EE14:
		    ulong local28 = 0
		    System.Int64 local29 = 4
		    System.UInt32 local30 = local29 - 1

		    ..ctor()
		    ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		    Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		      = collisionWorldAndComplete.
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		    SingletonAccessor`1<ProjectM.ServerTime> _ServerTime = this._ServerTime
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem2._PrefabGuidToEntityMap
		    SingletonAccessor`1<ProjectM.DayNightCycle> _DayNightCycle = this._DayNightCycle
		    SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings
		    SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		    ProjectM.GameplayConditionChecker gameplayConditionChecker = ProjectM.GameplayConditionChecker.Create()

		    ProjectM.AbilityGetters abilityGetters = ProjectM.AbilityGetters.Create()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    ProjectM.PrefabGuidComponent feed = biteParent2.Feed

		    System.Int32 guidHash = feed.GuidHash

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local64 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_18072F129
            endif
		     += 8

		    INSN_18072F129:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		    System.Int64 local70 = 1
		    ulong local71 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant67 != 0)
                goto INSN_18072F7F7
            endif

		    if (local70 == 0)
                goto INSN_18072F1CD
            endif
		    System.UInt32 local73 = local70 - 1

		    INSN_18072F1CD:

		    .WriteToDisplayClass()

		    .GetKeyInputMap()
		    LocalizedText keybind = biteParent2.Keybind

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    System.String format = localizedKeyValue.IntValue.Format
		    System.String format2 = localizedKeyValue.FloatValue.Format
		    System.Type _ValueType = localizedKeyValue._ValueType

		    keybind.SetKeyValue()
		      = localizedKeyValue.
		    UnityEngine.UI.Image icon = biteParent2.Icon

		    if ( == 0)
                goto INSN_18072F2C6
            endif

		    INSN_18072F2C6:
		    UnityEngine.Sprite bite_Active = biteParent2.Bite_Active

		    icon.sprite = bite_Active
		    LocalizedText cooldownText = biteParent2.CooldownText

		    UnityEngine.GameObject gameObject = cooldownText.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)

		    if (local6 == 0)
                goto INSN_18072F3D5
            endif
		    ProjectM.UI.LocalizationTimeKeys timeKeys = biteParent2.TimeKeys

		    StunLocalization.LocalizedString localizedString = .BuildTimeString()
		    ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		    LocalizedText cooldownText2 = biteParent2.CooldownText

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		    System.String format3 = localizedKeyValue2.IntValue.Format
		    System.String format4 = localizedKeyValue2.FloatValue.Format
		    System.Type _ValueType2 = localizedKeyValue2._ValueType

		    cooldownText2.SetKeyValue()

		    INSN_18072F3D5:
		    StunShared.UI.Motion2DInOut motionInOut = biteParent2.MotionInOut
		    System.Boolean local106 = local6 == 0

		    StunShared.UI.Evaluateable/State state = motionInOut.Evaluate(local106) //(Boolean show)

		    if (biteParent2.IsHovered == False)
                goto INSN_18072F779
            endif
		    ProjectM.UI.FakeTooltip tooltip2 = biteParent2.Tooltip
		    UnityEngine.RectTransform _IconRect = biteParent2._IconRect
		    ulong local112 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_IconRect, local112) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18072F492
            endif
		    UnityEngine.UI.Image icon2 = biteParent2.Icon

		    UnityEngine.RectTransform component = icon2.GetComponent<UnityEngine.RectTransform>()
		    biteParent2._IconRect = component

		    INSN_18072F492:
		    UnityEngine.RectTransform _IconRect2 = biteParent2._IconRect

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z
		    UnityEngine.UI.Image icon3 = biteParent2.Icon
		    UnityEngine.Sprite m_Sprite = icon3.m_Sprite
		    StunLocalization.LocalizationKey lKey_BiteHeader = biteParent2.LKey_BiteHeader
		    StunLocalization.LocalizationKey lKey_Ability = biteParent2.LKey_Ability
		    System.Int64 local125 = 1

		    System.String string = StunLocalization.Localization.Get(lKey_Ability, local125) //(LocalizationKey key, Boolean logIfNotExists)
		    StunLocalization.LocalizationKey lKey_BiteText = biteParent2.LKey_BiteText
		    System.Int64 local129 = 1

		    System.String string2 = StunLocalization.Localization.Get(lKey_BiteText, local129) //(LocalizationKey key, Boolean logIfNotExists)
		    StunLocalization.LocalizationKey lKey_BiteSubText = biteParent2.LKey_BiteSubText
		    System.Int64 local133 = 1

		    System.String string3 = StunLocalization.Localization.Get(lKey_BiteSubText, local133) //(LocalizationKey key, Boolean logIfNotExists)
		    ulong local135 = 0
		    ulong local136 = 0

		    System.Boolean boolean3 = tooltip2.SetTooltip()

		    if (boolean3 != False)
                goto INSN_18072F78D
            endif

		    INSN_18072F779:
		    ProjectM.UI.FakeTooltip tooltip3 = biteParent2.Tooltip

		    tooltip3.DisableTooltip()

		    INSN_18072F78D:

		    .Dispose()

		    if (m_Sprite != 0)
                goto INSN_18072F85C
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18072F7F7:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18072F85C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupSlotBuffer>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupSlotBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000002EA$BurstDirectCall()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0

		local0..ctor()
		return


