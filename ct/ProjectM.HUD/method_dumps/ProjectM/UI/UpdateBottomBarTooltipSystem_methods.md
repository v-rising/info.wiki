Type: UpdateBottomBarTooltipSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.BottomBarParent bottomBar = _UIDataSystem.UI.BottomBar
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bottomBar, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.BottomBarParent bottomBar2 = _UIDataSystem2.UI.BottomBar
		    ProjectM.UI.ActionBarParent actionBar = bottomBar2.ActionBar
		    System.Collections.Generic.List`1<ProjectM.UI.ActionBarEntry> entries = actionBar.Entries

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        if ( != 0)
		              = local2.
		            ulong local15 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
		                ProjectM.UI.FakeTooltip fakeTooltip = bottomBar2.FakeTooltip
		                System.Int32 6 = 6

		                fakeTooltip.SetPivot(6) //(PivotPresets pivotPresets)
		                ProjectM.UI.FakeTooltip fakeTooltip2 = bottomBar2.FakeTooltip

		                UnityEngine.RectTransform rect = local2.Rect
		                System.Int32 1 = 1

		                UnityEngine.Vector3 anchoredPosition = ProjectM.UI.RectTransformExtensions.GetAnchoredPosition()
		                System.Single single = anchoredPosition.z

		                UnityEngine.Vector3 up = UnityEngine.Vector3.up
		                System.Single single2 = up.z
		                ulong local28 = 0

		                System.Int32 height = UnityEngine.Screen.height
		                System.UInt64 local31 = (System.UInt64) height / 36
		                local31 += local31
		                  = local2.
		                ProjectM.UI.UIDataSystem _UIDataSystem3 = this._UIDataSystem
		                Unity.Entities.Entity controlledEntity = _UIDataSystem3.LocalUser.ControlledEntity
		                ulong local36 = 0

		                ..ctor(controlledEntity) //(T value)
		                ulong local37 = 0
		                  = local2.

		                ..ctor(controlledEntity) //(T value)
		                ulong local38 = 0
		                ulong local39 = 0
		                ulong local40 = 0

		                System.Boolean boolean3 = fakeTooltip2.SetTooltip()
		            endif
                    
		            local1 += 1

		            .Dispose()

		            if (constant76 != 0)
                        goto INSN_1827D2CCB
                    endif

		            if (local1 == 0)
                        goto INSN_1827D0E88
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_1827D0E88:

		            Unity.Entities.EntityManager entityManager = .EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.Health>()

		            if (boolean4 == False)
                        goto INSN_1827D13F0
                    endif

		            Unity.Entities.EntityManager entityManager2 = .EntityManager

		            ProjectM.Health componentData = .GetComponentData<ProjectM.Health>()
		            ProjectM.ModifiableFloat maxHealth = componentData.MaxHealth

		            Unity.Core.TimeData time = .Time

		            [instruction error - managed method being called is null]
		            ulong local65 = 0

		            .ScheduleTimeInitialize()

		            .CompleteDependency()
		            ulong local68 = 0

		            System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		            if (jobCompilerEnabled == False)
                        goto INSN_1827D0FD7
                    endif
		             += 8

		            INSN_1827D0FD7:
		            Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.UpdateBottomBarTooltipSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		            Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.UpdateBottomBarTooltipSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		            local51 += 1
		            ulong local73 = 0

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local65) //(IntPtr markerPtr)

		            if (constant101 != 0)
                        goto INSN_1827D2CD6
                    endif

		            if (local51 == 0)
                        goto INSN_1827D10A5
                    endif
		            System.Int32 local76 = local51 - 1

		            INSN_1827D10A5:

		            [instruction error - managed method being called is null]

		            Unity.Entities.EntityManager entityManager3 = .EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.UI.HealthBarHUD>()

		            if ( != 632)
                        goto INSN_1827D1106
                    endif

		            INSN_1827D1106:

		            System.Single single3 = UnityEngine.Mathf.Max()
		            ulong local85 = 0

		            System.Single single4 = UnityEngine.Mathf.Clamp(local2, local85, 1) //(Single value, Single min, Single max)
		            ulong local88 = 0

		            System.Single single5 = UnityEngine.Mathf.Clamp(single4, local88, 1) //(Single value, Single min, Single max)

		            System.Single single6 = UnityEngine.Mathf.Lerp()

		            [instruction error - managed method being called is null]

		            System.Single single7 = UnityEngine.Mathf.Max()
		            ProjectM.UI.CharacterHUDEntry healthbar = bottomBar2.Healthbar
		            UnityEngine.UI.Image image = healthbar.Image

		            StunShared.UI.UIHelper.SetFillAmount()
		            ProjectM.UI.CharacterHUDEntry healthbar2 = bottomBar2.Healthbar
		            UnityEngine.UI.Image recentDamageTakenImage = healthbar2.RecentDamageTakenImage

		            StunShared.UI.UIHelper.SetFillAmount(recentDamageTakenImage, single6) //(Image image, Single fillAmount)
		            ProjectM.UI.CharacterHUDEntry healthbar3 = bottomBar2.Healthbar
		            UnityEngine.UI.Image absorbImage = healthbar3.AbsorbImage

		            StunShared.UI.UIHelper.SetFillAmount()
		            ProjectM.UI.CharacterHUDEntry healthbar4 = bottomBar2.Healthbar
		            UnityEngine.UI.Image recoveryImage = healthbar4.RecoveryImage

		            StunShared.UI.UIHelper.SetFillAmount()
		            LocalizedText text_CurrentHealth = bottomBar2.Text_CurrentHealth

		            System.String string = CachedStrings.StandardN0()

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            System.String format = localizedKeyValue.IntValue.Format
		            System.String format2 = localizedKeyValue.FloatValue.Format
		            System.Type _ValueType = localizedKeyValue._ValueType

		            text_CurrentHealth.SetKeyValue()
		            LocalizedText text_CurrentHealth2 = bottomBar2.Text_CurrentHealth

		            System.String string2 = CachedStrings.StandardN0()

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		            System.String format3 = localizedKeyValue2.IntValue.Format
		            System.String format4 = localizedKeyValue2.FloatValue.Format
		            System.Type _ValueType2 = localizedKeyValue2._ValueType

		            text_CurrentHealth2.SetKeyValue()

		            INSN_1827D13F0:
		            ProjectM.UI.BuffBarParent buffBarParent = bottomBar2.BuffBarParent
		            ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data> buffsSelectionGroup = buffBarParent.BuffsSelectionGroup

		            System.Boolean boolean6 = buffsSelectionGroup.TryGetHoveredEntry(local1) //(T& entry)

		            if (boolean6 == False)
                        goto INSN_1827D1888
                    endif

		            Unity.Entities.World world = .World

		            ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap
		              = local1.

		            Unity.Entities.Entity item = .Item

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            ProjectM.ShowOnBuffBarData componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.ShowOnBuffBarData>(entityManager4, item) //(EntityManager manager, Entity entity)

		            if (componentData2.UseParentNameAndDescription != False)
                        goto INSN_1827D1F5A
                    endif
		            ProjectM.UI.FakeTooltip fakeTooltip3 = bottomBar2.FakeTooltip

		            UnityEngine.RectTransform rect2 = local1.Rect
		            System.Int32 3 = 3

		            UnityEngine.Vector3 anchoredPosition2 = ProjectM.UI.RectTransformExtensions.GetAnchoredPosition()
		            System.Single single8 = anchoredPosition2.z

		            UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		            System.Single single9 = up2.z
		            ulong local149 = 0

		            System.Int32 height2 = UnityEngine.Screen.height
		             += height2
		            System.UInt64 local152 = (System.UInt64) height2 / 45
		            local152 += local152
		            UnityEngine.Sprite icon = componentData2.Icon
		            StunLocalization.LocalizationKey header = componentData2.Header
		            ProjectM.UI.BuffBarParent buffBarParent2 = bottomBar2.BuffBarParent
		            StunLocalization.LocalizationKey lKey_Buff = buffBarParent2.LKey_Buff
		            System.Int64 local158 = 1

		            System.String string3 = StunLocalization.Localization.Get(lKey_Buff, local158) //(LocalizationKey key, Boolean logIfNotExists)

		            Unity.Entities.EntityManager entityManager5 = .EntityManager

		            StunLocalization.LocalizedString localizedString = .Build()
		            ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		            ulong local165 = 0
		            ulong local166 = 0

		            System.Boolean boolean7 = fakeTooltip3.SetTooltip()

		            INSN_1827D1888:
		            ProjectM.UI.BuffBarParent buffBarParent3 = bottomBar2.BuffBarParent
		            ProjectM.UI.GridSelectionGroup`2<BuffBarEntry,BuffBarEntry/Data> debuffsSelectionGroup = buffBarParent3.DebuffsSelectionGroup

		            System.Boolean boolean8 = debuffsSelectionGroup.TryGetHoveredEntry(local1) //(T& entry)

		            if (boolean8 == False)
                        goto INSN_1827D1D0D
                    endif

		            Unity.Entities.World world2 = .World

		            ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = existingSystem2._PrefabGuidToEntityMap
		              = local1.

		            Unity.Entities.Entity item2 = .Item

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            ProjectM.ShowOnBuffBarData componentData3 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.ShowOnBuffBarData>(entityManager6, item2) //(EntityManager manager, Entity entity)

		            UnityEngine.RectTransform rect3 = local1.Rect
		            System.Int32 3 = 3

		            UnityEngine.Vector3 anchoredPosition3 = ProjectM.UI.RectTransformExtensions.GetAnchoredPosition()
		            System.Single single10 = anchoredPosition3.z

		            UnityEngine.Vector3 up3 = UnityEngine.Vector3.up
		            System.Single single11 = up3.z
		            ulong local194 = 0

		            System.Int32 height3 = UnityEngine.Screen.height
		             += height3
		            System.UInt64 local197 = (System.UInt64) height3 / 45
		            local197 += local197



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	ProjectM.UI.EmptyAbilityEntryTooltipType ConveryIdToType(System.Int32 id)

		if (id != 1)

		    if (id != 4)

		        if (id != 5)

		            if (id != 6)
		                ulong local2 = 0
		                return local2
		            endif
                    
		            return 3
		        endif
                
		        return 2
		    endif
            
		    return 1
		endif
        
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	ProjectM.UI.EmptyAbilityEntryTooltipData GetEmptyAbilityBarSlotData(ProjectM.UI.BottomBarParent bottomBar, ProjectM.UI.EmptyAbilityEntryTooltipType type)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		  = type.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == il2cppMethodInfo)
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant16 != 0)
                goto INSN_1827D031F
            endif

		    if (local4 == 0)
                goto INSN_1827D02C8
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 70)
                goto INSN_1827D02E8
            endif

		    INSN_1827D02C8:
		    ulong local12 = 0

		    INSN_1827D02E8:
		    return constant15
		    throw new System.NullReferenceException()

		    INSN_1827D031F:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbsorbBuff>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.UpdateBottomBarTooltipSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.UpdateBottomBarTooltipSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.UpdateBottomBarTooltipSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbsorbBuff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UpdateBottomBarTooltipSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001CF$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


