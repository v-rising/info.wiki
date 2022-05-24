Type: JournalMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'JournalMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant32
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> list = new System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement>()

		list..ctor()
		this._AchievementSubTasksInProgress = list
		System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> list2 = new System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement>()

		list2..ctor()
		this._AchievementsClaimed = list2
		System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> list3 = new System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement>()

		list3..ctor()
		this._DiscoveredAchievements = list3
		System.Collections.Generic.HashSet`1<ProjectM.AchievementInProgressElement> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.AchievementInProgressElement>()

		hashSet..ctor()
		this._AllVBloods = hashSet
		System.Collections.Generic.List`1<ProjectM.VBloodClientDataTesting> list4 = new System.Collections.Generic.List`1<ProjectM.VBloodClientDataTesting>()

		list4..ctor()
		this._AllVBloods2 = list4
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> list5 = new System.Collections.Generic.List`1<ProjectM.AchievementEntryData>()

		list5..ctor()
		this._SortedAchievements = list5
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> list6 = new System.Collections.Generic.List`1<ProjectM.AchievementEntryData>()

		list6..ctor()
		this._AllEntriesData = list6

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = orCreateSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		Unity.Entities.EntityQuery _Query = this._Query
		this._CurrentCategori = 1

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614
		System.Int32 104 = 104
		ulong local2 = 0
		ulong local3 = 0
		this._FrameCounter = local3
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		System.Int64 local7 = 520

		_InputSystem.AddInputContext(this, world, local7) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize(this) //(JournalMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local10, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local18 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant22 == 0)

		    if (local18 != 0)
		        System.UInt32 local21 = local18 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local23 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1>(local23, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    ulong local29 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local23) //(IntPtr markerPtr)

		    if (constant33 != 0)
                goto INSN_180CCE79E
            endif

		    .Clear()
		    System.Int64 local31 = 32

		    while (local29 < )
		        ulong local32 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local18.
		        local32. = local29
		        ulong local33 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local18.
		        ulong local34 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local18.

		        ProjectM.PrefabGuidComponent component = local34.GetComponent<ProjectM.PrefabGuidComponent>()
		        local34.m_value = component
		        ulong local36 = 0
		        System.Int32 104 = 104
		        ulong local37 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local18.

		        .SetFromAuthoring(local36) //(AchievementAuthoring authoring)

		        .Add()
		        local29 += 1
		        local31 += 8
		    endwhile
            
		    return
		endif
        

		INSN_180CCE79E:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)

		if (controllerType == 1)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 120 = 120
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.VBloodClientDataTesting> _AllVBloods2 = this._AllVBloods2

		if ( == local6)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local10 = 0

		    .ScheduleTimeInitialize(this) //(JournalMenuMapper componentSystem)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local10, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    System.Int64 local18 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		    if (constant47 != 0)
                goto INSN_180CCFDD5
            endif

		    if (local18 != 0)
		        System.UInt32 local21 = local18 - 1
		    endif
            
		    System.Comparison`1<ProjectM.VBloodClientDataTesting> comparison = new System.Comparison`1<ProjectM.VBloodClientDataTesting>()

		    comparison..ctor()

		    comparison.Sort(comparison) //(Comparison`1 comparison)
		endif
        
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> _AchievementSubTasksInProgress = this._AchievementSubTasksInProgress

		_AchievementSubTasksInProgress.Clear()
		System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> _AchievementsClaimed = this._AchievementsClaimed

		_AchievementsClaimed.Clear()
		System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> _DiscoveredAchievements = this._DiscoveredAchievements

		_DiscoveredAchievements.Clear()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		ulong local28 = 0

		.ScheduleTimeInitialize(this) //(JournalMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(local28, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local6 += 1
		ulong local37 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local28) //(IntPtr markerPtr)

		if (constant69 != 0)
            goto INSN_180CCFDE0
        endif

		if (local6 == 0)
            goto INSN_180CCEDBB
        endif
		System.Int32 -1 = 4294967295

		INSN_180CCEDBB:

		.UpdateAchievementOrderBasedOnCompleted(local37) //(JournalSettings settings)

		if (-1 >= 1)
            goto INSN_180CCEE3F
        endif

		[instruction error - managed method being called is null]

		INSN_180CCEE3F:

		s_RunWithoutJobSystemDelegateFieldNoBurst2.StartUpdate()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_180CCEFB3
        endif

		if ( == 0)
            goto INSN_180CCEEC0
        endif
		ulong local47 = 0

		System.Boolean element = s_RunWithoutJobSystemDelegateFieldNoBurst2.GetElement(local1, local47) //(T& element, Int32 index)
		  = local1.
		  = local1.
		ulong local50 = 0

		s_RunWithoutJobSystemDelegateFieldNoBurst2.Set()
		  = local1.

		.SetupCategoryButtonListener(local1, local50) //(JournalCategoryEntry element, JournalCategoryType categoryType)
		  = local1.
		System.Int64 local53 = 1

		.interactable = local53
		  = local1.
		  = local1.
		System.Boolean local54 = "{il2cpp field on {'constant70' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x88}" == local1

		.ForceHilight = local54

		INSN_180CCEFB3:
		local38 += 1

		.Dispose()

		if (local38 != 0)
            goto INSN_180CCFE27
        endif

		if (local38 == 0)
            goto INSN_180CCF068
        endif
		System.Int32 local57 = local38 - 1

		INSN_180CCF068:

		s_RunWithoutJobSystemDelegateFieldNoBurst2.EndUpdate()

		local1.StartUpdate()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		T current = enumerator2.current
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_180CCFCB5
        endif

		System.Boolean element2 = local1.GetElement()

		if (element2 == False)
            goto INSN_180CCF202
        endif

		.AddButtonListener()

		INSN_180CCF202:
		  = local3.

		[instruction error - managed method being called is null]
		local3. = current
		local3. = current
		local3. = local61
		local3. = current
		local3. = local62
		local3. = current
		local3. = local63

		Unity.Entities.EntityManager entityManager = .EntityManager

		StunLocalization.LocalizedString localizedString = ProjectM.UI.JournalHelper.FetchRewardString()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		System.Boolean isAchievementClaimedV2 = .IsAchievementClaimedV2()
		  = local3.

		if (isAchievementClaimedV2 == False)
            goto INSN_180CCF34C
        endif

		INSN_180CCF34C:

		local3.alpha = 1
		  = local3.

		local3.set_sprite()
		  = local3.

		local3.Set()
		  = local3.

		local3.Set()
		  = local3.

		if (isAchievementClaimedV2 == False)
            goto INSN_180CCF41F
        endif

		INSN_180CCF41F:

		local3.SetColor()
		  = local3.

		local3.Set()
		  = local3.

		if (isAchievementClaimedV2 == False)
            goto INSN_180CCF4B1
        endif

		INSN_180CCF4B1:

		local3.SetColor()

		System.Boolean boolean3 = local3.Equals()

		if (boolean3 != False)
            goto INSN_180CCF578
        endif

		local3.SetQuestText()
		  = local3.
		ulong local98 = 0
		  = local3.

		if (local3 == 0)
            goto INSN_180CCF982
        endif
		ulong local99 = 0

		while (local99 < )

		    INSN_180CCF578:
		    ulong local100 = 0
		      = local99.
		      = local100.
		      = local3.

		    System.Boolean boolean4 = .TryGetValue()

		    Unity.Entities.EntityManager entityManager2 = local99.EntityManager

		    System.Boolean boolean5 = .HasComponent<ProjectM.CharacterHUD>(local4) //(Entity entity)

		    if (boolean5 != False)

		        Unity.Entities.EntityManager entityManager3 = local99.EntityManager

		        ProjectM.CharacterHUD componentData = .GetComponentData<ProjectM.CharacterHUD>()
		        System.Byte byte0058 = componentData.Name.bytes.byte0058
		        System.Int32 int32 = componentData.LocalizedName._b

		        System.String string = StunLocalization.Localization.Get()
		          = local98.
		        System.Int64 local115 = 1
		        StunLocalization.LocalizedKeyValue[] local116 = new StunLocalization.LocalizedKeyValue[1]

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		        local116[0] = constant198
		        local116[0] = local120
		        local116[0] = local121
		        local116[0] = local122

		        System.Boolean boolean6 = .Set()
		          = local3.

		        .Set(local100) //(LocalizedString localizedString)
		        System.Int64 local128 = local99 * 28
		        local98 += 1

		        UnityEngine.RectTransform rect = local99.Rect
		        System.Int64 local132 = 1

		        StunShared.UI.UIHelper.SetActive(rect, local132) //(RectTransform transform, Boolean isActive)

		        System.Int32 subTaskProgress = ProjectM.UI.JournalHelper.GetSubTaskProgress()
		        local57 = subTaskProgress
		        System.Boolean local135 = subTaskProgress <= constant208

		        if (subTaskProgress >= constant208)
                    goto INSN_180CCF87B
                endif

		        if (local57 <= 0)
                    goto INSN_180CCF88A
                endif

		        INSN_180CCF87B:

		        INSN_180CCF88A:
		          = local99.

		        [instruction error - managed method being called is null]

		        local99.SetQuestText()
		        local99 += 1
		    endwhile
            
		    goto INSN_180CCF982
            
		      = local3.
		    local99. = 0

		    if ( == 0)
                goto INSN_180CCF913
            endif
		    //Looks like there should be an integer division here but the divisor couldn't be resolved.
		    local140 += local140
		    System.UInt64 local142 = (System.UInt64) constant208 / 100
		    local142 += local142

		    INSN_180CCF913:

		    System.Int32 int322 = System.Math.Min(local140, local142) //(Int32 val1, Int32 val2)

		    local99.SetQuestText()
		    local99 += 1

		    INSN_180CCF982:

		    UnityEngine.RectTransform rect2 = local98.Rect

		    [instruction error - managed method being called is null]
		    local98 += 1
		endwhile
        
		goto INSN_180CCFF09
        

		System.Boolean isAchievementCompletedV2 = .IsAchievementCompletedV2()

		if (isAchievementCompletedV2 == False)
            goto INSN_180CCFB85
        endif

		if ( != 0)
            goto INSN_180CCFAB8
        endif
		  = local3.

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality()
		  = local3.

		UnityEngine.GameObject gameObject = local142.gameObject
		System.Int64 local159 = 1

		StunShared.UI.UIHelper.SetActive(gameObject, local159) //(GameObject gameObject, Boolean isActive)
		  = local3.

		StunShared.UI.UIHelper.SetActive()
		  = local3.

		UnityEngine.GameObject gameObject2 = local3.gameObject
		ulong local165 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local165) //(GameObject gameObject, Boolean isActive)

		INSN_180CCFAB8:
		  = gameObject2.
		  = gameObject2.

		System.Boolean boolean8 = UnityEngine.Object.op_Inequality()
		System.Boolean local169 = boolean8 != False
		  = local3.

		UnityEngine.GameObject gameObject3 = local142.gameObject
		System.Int64 local173 = 1

		StunShared.UI.UIHelper.SetActive(gameObject3, local173) //(GameObject gameObject, Boolean isActive)
		  = local3.

		StunShared.UI.UIHelper.SetActive()
		  = local3.

		UnityEngine.GameObject gameObject4 = local3.gameObject

		INSN_180CCFB85:
		  = gameObject4.
		  = local3.

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality()
		System.Boolean local182 = boolean9 != False
		  = local3.

		UnityEngine.GameObject gameObject5 = local169.gameObject
		ulong local186 = 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local186) //(GameObject gameObject, Boolean isActive)
		  = local3.

		StunShared.UI.UIHelper.SetActive()
		  = local3.

		UnityEngine.GameObject gameObject6 = local3.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject6, local182) //(GameObject gameObject, Boolean isActive)

		if ( < 1)

		    UnityEngine.RectTransform rect3 = local3.Rect

		    UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(rect3) //(RectTransform layoutRoot)

		    INSN_180CCFCB5:

		    .Dispose()

		    if (local57 != 0)
                goto INSN_180CCFF82
            endif

		    local1.EndUpdate()

		    if ( >= 1)
                goto INSN_180CCFD71
            endif

		    UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(local1) //(RectTransform layoutRoot)

		    INSN_180CCFD71:
		    . = 0
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void ResetScroll(UnityEngine.UI.ScrollRect scrollView)
		UnityEngine.RectTransform m_Viewport = scrollView.m_Viewport

		UnityEngine.UI.LayoutRebuilder.ForceRebuildLayoutImmediate(m_Viewport) //(RectTransform layoutRoot)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void SetupCategoryButtonListener(ProjectM.UI.JournalCategoryEntry element, ProjectM.JournalCategoryType categoryType)
		System.Int32 local3 = categoryType.value__
		ProjectM.UI.JournalMenuMapper/<>c__DisplayClass24_0 enumeratorInstance = new ProjectM.UI.JournalMenuMapper/<>c__DisplayClass24_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.categoryType = local3
		ProjectM.UI.SimpleStunButton button = element.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = button.m_OnClick

		m_OnClick.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton button2 = element.Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = button2.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(enumeratorInstance, {'<SetupCategoryButtonListener>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void AddButtonListener(ProjectM.UI.AchievementEntry element)
		ProjectM.UI.JournalMenuMapper/<>c__DisplayClass25_0 enumeratorInstance = new ProjectM.UI.JournalMenuMapper/<>c__DisplayClass25_0()

		enumeratorInstance..ctor()
		enumeratorInstance.element = element
		enumeratorInstance.<>4__this = this
		ProjectM.UI.AchievementEntry element = enumeratorInstance.element
		ProjectM.UI.SimpleStunButton claimButton = element.ClaimButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = claimButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(enumeratorInstance, {'<AddButtonListener>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void UpdateAchievementOrderBasedOnCompleted(ProjectM.UI.JournalSettings settings)
		. = 18446744073709551614
		System.Int32 80 = 80
		System.Int32 104 = 104
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements = this._SortedAchievements

		_SortedAchievements.Clear()
		System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _AllEntriesData = this._AllEntriesData

		while (local5 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _AllEntriesData._items
		    T t = _items[local5]

		    if (_items == this._CurrentCategori)
		        System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _AllEntriesData2 = this._AllEntriesData
		        T local12 = _items[0]
		        T local13 = _items[2]
		        T local14 = _items[4]
		        T local15 = _items[6]

		        System.Boolean isDepencencyClear = this.IsDepencencyClear()

		        if (isDepencencyClear != False)
		            System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements2 = this._SortedAchievements
		            System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _AllEntriesData3 = this._AllEntriesData
		              = isDepencencyClear.
		              = isDepencencyClear.
		              = isDepencencyClear.
		              = isDepencencyClear.
		              = isDepencencyClear.

		            _SortedAchievements2.Add()
		        endif
                
		        local5 += 1
		        local5 += 104
		        System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _AllEntriesData4 = this._AllEntriesData
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.VBloodClientDataTesting> _AllVBloods2 = this._AllVBloods2

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		    T current = enumerator.current
		      = enumerator.
		      = enumerator.
		      = enumerator.

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_180CD1168
            endif

		    if (boolean != this._CurrentCategori)
                goto INSN_180CD0F80
            endif

		    if (current == 0)
                goto INSN_180CD1015
            endif

		    System.Boolean isDiscovered = this.IsDiscovered()

		    if (isDiscovered == False)
                goto INSN_180CD0F80
            endif

		    INSN_180CD1015:
		    System.Int32 104 = 104
		    StunLocalization.LocalizationKey lKey_HuntVBlood = settings.LKey_HuntVBlood

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
                goto INSN_180CD108C
            endif

		    INSN_180CD108C:
		    local5 += 1
		    ulong local41 = 0

		    [instruction error - managed method being called is null]
		    System.Collections.Generic.List`1<ProjectM.AchievementEntryData> _SortedAchievements3 = this._SortedAchievements

		    _SortedAchievements3.Add()

		    INSN_180CD1168:

		    .Dispose()

		    if (local48 != 0)
                goto INSN_180CD11E1
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_180CD11E1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Int32 SortVBloodDataBySortOrder(ProjectM.VBloodClientDataTesting a, ProjectM.VBloodClientDataTesting b)
		  = b.

		System.Int32 int32 = .CompareTo()

		if (int32 == 0)

		    System.Int32 int322 = a.CompareTo()
		endif
        
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Boolean IsDepencencyClear(ProjectM.PrefabGUID dependency)
		System.Int32 local3 = dependency.GuidHash
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local4 == 0)
		    System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> _AchievementsClaimed = this._AchievementsClaimed

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        [instruction error - managed method being called is null]

		        if (boolean != False)
		            local6 += 1
		        else
		            local6 += 1
		        endif
                

		        .Dispose()

		        if (constant17 != 0)
                    goto INSN_180CCD6A6
                endif

		        if (local6 == 0)
                    goto INSN_180CCD680
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 82)
                    goto INSN_180CCD680
                endif
		        return local5

		        INSN_180CCD680:
		        ulong local17 = 0
		        return local17
		    endif
            
		    return True

		    INSN_180CCD6A6:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Boolean IsDiscovered(ProjectM.PrefabGUID achievementGUID)
		System.Int32 local3 = achievementGUID.GuidHash
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.AchievementDiscoveredElement> _DiscoveredAchievements = this._DiscoveredAchievements

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant16 != 0)
                goto INSN_180CCD83B
            endif

		    if (local6 == 0)
                goto INSN_180CCD822
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 65)
                goto INSN_180CCD822
            endif
		    return local5

		    INSN_180CCD822:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()

		    INSN_180CCD83B:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Boolean IsCompleted(ProjectM.AchievementEntryData achievement)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> _AchievementSubTasksInProgress = this._AchievementSubTasksInProgress

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		          = achievement.
		        System.Boolean local11 = local2 <= boolean
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant16 != 0)
                goto INSN_180CCD4EF
            endif

		    if (local4 == 0)
                goto INSN_180CCD4E5
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 88)
                goto INSN_180CCD4E5
            endif
		    return local3

		    INSN_180CCD4E5:
		    throw new System.NullReferenceException()

		    INSN_180CCD4EF:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Boolean IsAchievementCompletedV2(ProjectM.PrefabGUID achievementGuid)
		System.Int32 local2 = achievementGuid.GuidHash
		ulong local4 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    ulong local8 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = this.HasComponent<ProjectM.AchievementSubTaskEntry>(local8) //(Entity entity)
		    ulong local11 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    if (boolean2 != False)
                goto INSN_180CCD25F
            endif

		    System.Boolean boolean3 = this.HasComponent<ProjectM.VBloodConsumeSource>(local11) //(Entity entity)

		    if (boolean3 != False)
		        System.Int32 1 = 1

		        System.Boolean isSubTaskCompleted = this.IsSubTaskCompleted()

		        if (isSubTaskCompleted != False)
                    goto INSN_180CCD335
                endif
		    endif
            
		    ulong local16 = 0
		    return local16

		    INSN_180CCD25F:

		    Unity.Entities.DynamicBuffer`1<ProjectM.AchievementSubTaskEntry> buffer = .GetBuffer<ProjectM.AchievementSubTaskEntry>()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_180CCD335
            endif

		    ProjectM.AchievementSubTaskEntry item = .Item
		    ProjectM.PrefabGUID local20 = item.PrefabGuid
		    ProjectM.PrefabGUID local21 = item.PrefabGuid

		    System.Boolean boolean4 = .TryGetValue()

		    if (boolean4 != False)
		        ulong local23 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.AchievementSubTaskEntry componentData = this.GetComponentData<ProjectM.AchievementSubTaskData>(local23) //(Entity entity)
		        System.Int32 local27 = local21.GuidHash

		        System.Boolean isSubTaskCompleted2 = this.IsSubTaskCompleted()

		        if (isSubTaskCompleted2 != False)
		            local4 += 1

		            System.Int32 length2 = this.Length

		            INSN_180CCD335:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Boolean IsSubTaskCompleted(ProjectM.PrefabGUID prefabGuid, System.Int32 requiredCompletedCount)
		System.Int32 local3 = prefabGuid.GuidHash
		System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> _AchievementSubTasksInProgress = this._AchievementSubTasksInProgress
		ulong local5 = 0
		System.Int32 32 = 32

		while (local5 < )
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _AchievementSubTasksInProgress._items
		     local10 = _items[]

		    [instruction error - managed method being called is null]

		    if (_AchievementSubTasksInProgress != 0)
		        System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> _AchievementSubTasksInProgress2 = this._AchievementSubTasksInProgress
		        local5 += 1
		         += 8
		    endwhile
            
		    goto INSN_180CCD904
            
		    System.Int64 local12 = 1

		    INSN_180CCD904:
		    return local12
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Boolean IsAchievementClaimedV2(ProjectM.PrefabGUID achievementGuid)
		System.Int32 local3 = achievementGuid.GuidHash
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> _AchievementsClaimed = this._AchievementsClaimed

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        local6 += 1
		    else
		        local6 += 1
		    endif
            

		    .Dispose()

		    if (constant16 != 0)
                goto INSN_180CCD0EB
            endif

		    if (local6 == 0)
                goto INSN_180CCD0D2
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 65)
                goto INSN_180CCD0D2
            endif
		    return local5

		    INSN_180CCD0D2:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()

		    INSN_180CCD0EB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void <OnStartRunning>b__18_0(ProjectM.UI.AnnouncementHUDParent annoucementParent)
		this._AnnoucementParent = annoucementParent



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void <OnStartRunning>b__18_1(Unity.Entities.Entity entity, ProjectM.UI.JournalMenu menu)
		this._Menu = menu
		ProjectM.UI.AchievementsCollection achievements = menu.Achievements
		System.Collections.Generic.List`1<ProjectM.AchievementAuthoring> entries = achievements.Entries
		this._Achievements = entries
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void <OnUpdate>b__22_0(Unity.Entities.Entity entity, ProjectM.VBloodConsumeSource& src)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		ulong local5 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		System.Boolean boolean = _GameDataSystem.TryGet<ProjectM.ManagedJournalTooltip>()

		if (boolean != False)
		      = boolean.
		      = boolean.
		      = boolean.
		else
		endif
        
		ulong local10 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.VBloodConsumeSource componentData = this.GetComponentData<ProjectM.VBloodConsumeSource>(local10) //(Entity entity)
		System.Collections.Generic.List`1<ProjectM.VBloodClientDataTesting> _AllVBloods2 = this._AllVBloods2
		ProjectM.PrefabGUID tooltipGUID = src.TooltipGUID

		_AllVBloods2.Add(local5) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void <OnUpdate>b__22_1(Unity.Entities.Entity entity, ProjectM.AchievementOwner& owner)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = .TryGetSyncedEntity(local4) //(Entity& entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AchievementInProgressElement> buffer = .GetBuffer<ProjectM.AchievementInProgressElement>()

		    System.Int32 length = .Length

		    if (length > 0)
		        System.Collections.Generic.List`1<ProjectM.AchievementInProgressElement> _AchievementSubTasksInProgress = this._AchievementSubTasksInProgress

		        ProjectM.AchievementInProgressElement item = .Item

		        _AchievementSubTasksInProgress.Add(item) //(T item)
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    Unity.Entities.DynamicBuffer`1<ProjectM.AchievementClaimedElement> buffer2 = .GetBuffer<ProjectM.AchievementClaimedElement>()

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_180CD05B4
            endif
		    System.Collections.Generic.List`1<ProjectM.AchievementClaimedElement> _AchievementsClaimed = this._AchievementsClaimed

		    ProjectM.AchievementClaimedElement item2 = .Item
		    ProjectM.PrefabGUID local18 = item2.AchievementPrefabGuid

		    _AchievementsClaimed.Add()
		    local4 += 1

		    System.Int32 length4 = .Length

		    INSN_180CD05B4:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnnouncementHUDParent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant37
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant43' (constant value of type System.UInt16)}, local11, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local15 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local15[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.JournalMenu>()
		local18[0] = componentType2
		entityQueryDesc2.All = local18

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob1_entityQuery = constant61
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local24 = 0
		ulong local25 = 0
		System.Int32 constant67 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob1", {'constant67' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob1_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.JournalMenuMapper.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant69
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local32 = 0
		ulong local33 = 0
		System.Int32 constant75 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant75' (constant value of type System.UInt16)}, local32, local33) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr3
		Unity.Entities.EntityQueryDesc[] local35 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local35[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local38 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local38[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AchievementOwner>()
		local38[1] = componentType4
		entityQueryDesc3.All = local38

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant96
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local44 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local44, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local45 = 0
		ulong local46 = 0
		System.Int32 constant102 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant102' (constant value of type System.UInt16)}, local45, local46) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.AnnouncementHUDParent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.JournalMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodConsumeSource>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hideable>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AchievementOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


