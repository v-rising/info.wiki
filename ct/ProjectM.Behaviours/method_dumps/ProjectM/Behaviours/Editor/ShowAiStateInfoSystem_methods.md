Type: ShowAiStateInfoSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void OnCreate()

		UnityEngine.GameObject gameObject = UnityEngine.Resources.Load<UnityEngine.GameObject>("PrefabPicker/PrefabPicker_PickerButton") //(String path)
		this._PickerButtonPrefab = gameObject
		System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list..ctor()
		this._Instances = list
		ulong local3 = 0
		System.Int32 4 = 4

		..ctor(256, 4) //(Int32 initialCapacity, Allocator allocator)
		this._Rects = local3
		System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element> list2 = new System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element>()

		list2..ctor(256) //(Int32 capacity)
		this._Elements = list2
		UnityEngine.GameObject _PickerButtonPrefab = this._PickerButtonPrefab

		UnityEngine.UI.Text componentInChildren = _PickerButtonPrefab.GetComponentInChildren<UnityEngine.UI.Text>(True) //(Boolean includeInactive)

		UnityEngine.TextGenerationSettings generationSettings = .GetGenerationSettings()
		this._TextGenerationSettings = constant33
		System.Single single = generationSettings.color.b
		this._TextGenerationSettings = single
		System.Boolean richText = generationSettings.richText
		this._TextGenerationSettings = richText
		System.Boolean alignByGeometry = generationSettings.alignByGeometry
		this._TextGenerationSettings = alignByGeometry
		UnityEngine.VerticalWrapMode verticalOverflow = generationSettings.verticalOverflow
		this._TextGenerationSettings = verticalOverflow
		UnityEngine.Vector2 pivot = generationSettings.pivot
		this._TextGenerationSettings = pivot
		UnityEngine.TextGenerator textGenerator = new UnityEngine.TextGenerator()
		System.Int32 100 = 100

		textGenerator..ctor(100) //(Int32 initialCapacity)
		this._TextGenerator = textGenerator

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant40
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void OnDestroy()

		this.DestroyResources()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void CreateResources()
		UnityEngine.GameObject _CanvasGO = this._CanvasGO
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_CanvasGO, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		    gameObject..ctor("AiDebugCanvas") //(String name)
		    this._CanvasGO = gameObject
		    UnityEngine.GameObject _CanvasGO2 = this._CanvasGO

		    UnityEngine.Object.DontDestroyOnLoad(_CanvasGO2) //(Object target)
		    UnityEngine.GameObject _CanvasGO3 = this._CanvasGO

		    UnityEngine.Canvas canvas = _CanvasGO3.AddComponent<UnityEngine.Canvas>()
		    ulong local12 = 0

		    canvas.renderMode = local12
		    UnityEngine.GameObject _CanvasGO4 = this._CanvasGO

		    UnityEngine.UI.GraphicRaycaster graphicRaycaster = _CanvasGO4.AddComponent<UnityEngine.UI.GraphicRaycaster>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void DestroyResources()
		UnityEngine.GameObject _CanvasGO = this._CanvasGO
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_CanvasGO, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject _CanvasGO2 = this._CanvasGO

		    UnityEngine.Object.Destroy(_CanvasGO2) //(Object obj)
		endif
        
		System.Collections.Generic.List`1<UnityEngine.GameObject> _Instances = this._Instances

		_Instances.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void OnUpdate()
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTimeAccessor = this._ServerTimeAccessor

		System.Double serverTime = ProjectM.AiUtility.GetServerTime(_ServerTimeAccessor) //(SingletonAccessor`1 accessor)

		System.Boolean boolean = base.HasSingleton<ProjectM.ShowAi>()

		if (boolean != False)

		    ProjectM.ShowAi singleton = .GetSingleton<ProjectM.ShowAi>()
		    System.Boolean drawState = singleton.DrawState

		    if (drawState == False)

		        if (constant13 == 0)
                    goto INSN_18246E5D5
                endif
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element> _Elements = this._Elements

		    _Elements.Clear()
		    UnityEngine.GameObject _CanvasGO = this._CanvasGO
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_CanvasGO, local10) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18246E5A1
            endif
		    UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		    gameObject..ctor("AiDebugCanvas") //(String name)
		    this._CanvasGO = gameObject
		    UnityEngine.GameObject _CanvasGO2 = this._CanvasGO

		    UnityEngine.Object.DontDestroyOnLoad(_CanvasGO2) //(Object target)
		    UnityEngine.GameObject _CanvasGO3 = this._CanvasGO

		    UnityEngine.Canvas canvas = _CanvasGO3.AddComponent<UnityEngine.Canvas>()
		    ulong local19 = 0

		    canvas.renderMode = local19
		    UnityEngine.GameObject _CanvasGO4 = this._CanvasGO

		    UnityEngine.UI.GraphicRaycaster graphicRaycaster = _CanvasGO4.AddComponent<UnityEngine.UI.GraphicRaycaster>()

		    INSN_18246E5A1:

		    this.FindPrefabs()
		    ulong local24 = 0

		    this.CreateButtonsFromElements(local24) //(Nullable`1 forceWidth)
		    return
		endif
        

		this.DestroyResources()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void FindPrefabs(ProjectM.ShowAi& showAi, System.Double serverTime)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 96 = 96

		if (showAi.DrawAggro != local7)
		    ulong local9 = 0
		    System.Int64 local10 = 256
		    System.Int32 3 = 3

		    ..ctor(local10, 3) //(Int32 initialCapacity, Allocator allocator)
		    ulong local11 = 0

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>FindPrefabs_LambdaJob0_entityQuery = this.<>FindPrefabs_LambdaJob0_entityQuery
		    ulong local19 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>FindPrefabs_LambdaJob0_profilerMarker = this.<>FindPrefabs_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0>()
		    System.Int64 local25 = 1
		    ulong local26 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant38 != 0)
                goto INSN_18246DD43
            endif

		    if (local25 == 0)
                goto INSN_18246D68E
            endif
		    System.UInt32 local28 = local25 - 1

		    INSN_18246D68E:

		    .WriteToDisplayClass()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_18246D9F4
            endif

		    T item = .Item
		      = .
		      = .
		      = .
		    ulong local35 = 0

		    UnityEngine.Camera main = UnityEngine.Camera.main

		    [instruction error - managed method being called is null]
		      = main.

		    UnityEngine.Vector3 vector3 = .WorldToScreenPoint()
		    System.Single single = vector3.z

		    if (main != 0)
                goto INSN_18246D930
            endif
		    System.Int64 local41 = 5
		    System.Object[] local42 = new System.Object[5]

		    System.String string = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.<FindPrefabs>g__FormatFloat|18_1(local3) //(Single v)
		    local42[0] = string

		    System.String string2 = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.<FindPrefabs>g__FormatFloat|18_1()
		    local42[1] = string2

		    System.String string3 = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.<FindPrefabs>g__FormatFloat|18_1(local3) //(Single v)
		    local42[2] = string3
		    local42[3] = string3

		    System.Single value = .Value

		    System.String string4 = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.<FindPrefabs>g__FormatFloat|18_1(value) //(Single v)
		    local42[4] = string4

		    System.String string5 = System.String.Format("Proximity: {0}, damage: {1}, external: {2}, weight: {3}, total: {4}", local42) //(String format, Object[] args)

		    INSN_18246D930:

		    System.String string6 = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.<FindPrefabs>g__FormatDouble|18_2()

		    .Add()
		    local26 += 1

		    System.Int32 length2 = .Length

		    INSN_18246D9F4:

		    System.Int32 length3 = .Length

		    .Dispose()
		endif
        

		if (showAi.DrawState == False)
            goto INSN_18246DD17
        endif
		ulong local62 = 0
		System.Int64 local63 = 256
		System.Int32 3 = 3

		..ctor(local63, 3) //(Int32 initialCapacity, Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		ulong local66 = 0

		.ScheduleTimeInitialize(this, local62) //(ShowAiStateInfoSystem componentSystem, <>c__DisplayClass18_1& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>FindPrefabs_LambdaJob1_entityQuery = this.<>FindPrefabs_LambdaJob1_entityQuery
		ulong local70 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_18246DAFD
        endif
		 += 8

		INSN_18246DAFD:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>FindPrefabs_LambdaJob1_profilerMarker = this.<>FindPrefabs_LambdaJob1_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1>(local66, <>FindPrefabs_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local76 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local66) //(IntPtr markerPtr)

		if (constant111 != 0)
            goto INSN_18246DD4E
        endif

		[instruction error - managed method being called is null]

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_18246DD06
        endif

		T item2 = .Item
		ulong local82 = 0

		UnityEngine.Camera main2 = UnityEngine.Camera.main

		[instruction error - managed method being called is null]
		  = main2.

		UnityEngine.Vector3 vector32 = .WorldToScreenPoint()

		System.String string7 = vector32.ToString()
		local88 = vector32

		.Add()
		local76 += 1

		System.Int32 length5 = .Length

		INSN_18246DD06:

		.Dispose()

		INSN_18246DD17:
		return
		throw new System.NullReferenceException()

		INSN_18246DD43:

		INSN_18246DD4E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void CreateButtonsFromElements(System.Nullable`1<System.Single> forceWidth)
		System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element> _Elements = this._Elements
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.GameObject> _Instances = this._Instances
		System.Int32 _size = _Instances._size

		if ( > _size)
		    UnityEngine.GameObject _CanvasGO = this._CanvasGO
		    UnityEngine.GameObject _PickerButtonPrefab = this._PickerButtonPrefab

		    UnityEngine.Transform transform = _CanvasGO.transform

		    UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(_PickerButtonPrefab, transform) //(T original, Transform parent)
		    System.Collections.Generic.List`1<UnityEngine.GameObject> _Instances2 = this._Instances

		    _Instances2.Add(gameObject) //(T item)
		    System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element> _Elements2 = this._Elements

		    if (_Elements2 == 0)
		    else

		        .Clear()
		        System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element> _Elements3 = this._Elements
		        ulong local14 = 0
		        System.Int64 local15 = 32

		        if (local14 < )
		            System.Collections.Generic.List`1<UnityEngine.GameObject> _Instances3 = this._Instances
		            ulong local17 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element> _Elements4 = this._Elements
		            ulong local20 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = _Elements4._items

		            [instruction error - managed method being called is null]

		            StunShared.UI.UIHelper.SetActive()

		            UnityEngine.RectTransform component = _Instances3.GetComponent<UnityEngine.RectTransform>()

		            UnityEngine.UI.Text componentInChildren = _Instances3.GetComponentInChildren<UnityEngine.UI.Text>()

		            UnityEngine.Vector2 sizeDelta = component.sizeDelta

		            Unity.Mathematics.float2 float2 = Unity.Mathematics.float2.op_Implicit(sizeDelta) //(Vector2 v)
		            UnityEngine.TextGenerator _TextGenerator = this._TextGenerator
		            UnityEngine.TextGenerationSettings _TextGenerationSettings = this._TextGenerationSettings
		            System.Single single = this._TextGenerationSettings.color.b

		            System.Single preferredWidth = _TextGenerator.GetPreferredWidth()

		            System.Single value = _TextGenerator.Value
		            preferredWidth = value

		            [instruction error - managed method being called is null]

		            component.set_sizeDelta()

		            [instruction error - managed method being called is null]

		            component.set_anchoredPosition()

		            componentInChildren.set_text()
		            UnityEngine.Color lABEL_COLOR = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.LABEL_COLOR

		            componentInChildren.color = lABEL_COLOR

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            ..ctor()

		            .Add(local3) //(T& value)
		            System.Collections.Generic.List`1<ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/Element> _Elements5 = this._Elements
		            local14 += 1
		            local15 += 8
		            local15 += 16

		            if (_Elements5 == 0)
		            endwhile
                    
		            goto INSN_18246CFDD
                    
		        else
		            System.Collections.Generic.List`1<UnityEngine.GameObject> _Instances4 = this._Instances
		            System.Int32 _size2 = _Elements3._size

		            while (_size2 < )
		                ulong local52 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items2 = _Instances4._items
		                 local54 = _items2[]

		                [instruction error - managed method being called is null]

		                StunShared.UI.UIHelper.SetActive()
		                System.Collections.Generic.List`1<UnityEngine.GameObject> _Instances5 = this._Instances
		                _size2 += 1
		                 += 8
		            endwhile
                    
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	static System.Void .cctor()

		UnityEngine.Color red = UnityEngine.Color.red
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.LABEL_COLOR = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	static System.String <FindPrefabs>g__FormatFloat|18_1(System.Single v)

		System.String string = .ToString("0.00") //(String format)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	static System.String <FindPrefabs>g__FormatDouble|18_2(System.Double v)

		System.String string = .ToString("0.00") //(String format)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.<>GetEntityQuery_ForFindPrefabs_LambdaJob0_From()
		this.<>FindPrefabs_LambdaJob0_entityQuery = constant19
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant29 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindPrefabs_LambdaJob0", {'constant29' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindPrefabs_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem.<>GetEntityQuery_ForFindPrefabs_LambdaJob1_From()
		this.<>FindPrefabs_LambdaJob1_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Behaviours.Editor.ShowAiStateInfoSystem/ProjectM.Behaviours.Editor.<>c__DisplayClass_FindPrefabs_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FindPrefabs_LambdaJob1", {'constant41' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>FindPrefabs_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local24 = 1
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowAi>()
		local25[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ShowAi_10 = constant48
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindPrefabs_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.AiDebugTarget>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AggroBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AggroConsumer>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFindPrefabs_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	static System.Void Initialize$<>c__DisplayClass_FindPrefabs_LambdaJob0_RunWithoutJobSystem_000006B8$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.Editor.ShowAiStateInfoSystem
	static System.Void Initialize$<>c__DisplayClass_FindPrefabs_LambdaJob1_RunWithoutJobSystem_000006C1$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


