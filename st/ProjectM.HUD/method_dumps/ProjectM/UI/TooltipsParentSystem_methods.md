Type: TooltipsParentSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem
	System.Void OnDestroy()
		ProjectM.UI.TooltipsParent _TooltipsParent = this._TooltipsParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_TooltipsParent, local3) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.TooltipsParent _TooltipsParent2 = this._TooltipsParent

		    UnityEngine.GameObject gameObject = _TooltipsParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.UI.TooltipsParent _TooltipsParent = this._TooltipsParent
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_TooltipsParent, local5) //(Object x, Object y)

		if (boolean != False)

		    System.Boolean isDefaultAttribute = base.IsDefaultAttribute()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant15 != 0)
                goto INSN_180FC7ECA
            endif
		endif
        
		System.Collections.Generic.List`1<ProjectM.UI.TooltipEntry/Data> _TooltipEntryDatas = this._TooltipEntryDatas

		_TooltipEntryDatas.Clear()
		ProjectM.UI.TooltipsParent _TooltipsParent2 = this._TooltipsParent
		StunShared.UI.EntryGroup`2<ProjectM.UI.TooltipEntry,ProjectM.UI.TooltipEntry/Data> tooltipEntries = _TooltipsParent2.TooltipEntries
		System.Collections.Generic.List`1<ProjectM.UI.TooltipEntry/Data> _TooltipEntryDatas2 = this._TooltipEntryDatas

		tooltipEntries.RefreshEntries(_TooltipEntryDatas2) //(List`1 entryData)
		return
		throw new System.NullReferenceException()

		INSN_180FC7ECA:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.TooltipEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.TooltipEntry/Data>()

		list..ctor()
		this._TooltipEntryDatas = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem
	System.Void <OnUpdate>b__3_0(ProjectM.UI.UICanvasBase canvas)
		UnityEngine.RectTransform tooltipsParent = canvas.TooltipsParent
		ProjectM.UI.TooltipsParent tooltipsParentPrefab = canvas.TooltipsParentPrefab

		ProjectM.UI.TooltipsParent tooltipsParent2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.TooltipsParent>(tooltipsParentPrefab, tooltipsParent) //(T prefab, RectTransform anchor)
		this._TooltipsParent = tooltipsParent2
		ProjectM.UI.TooltipsParent _TooltipsParent = this._TooltipsParent

		UnityEngine.Transform transform = _TooltipsParent.transform

		transform.set_localScale()
		ProjectM.UI.TooltipsParent _TooltipsParent2 = this._TooltipsParent

		UnityEngine.RectTransform rect = _TooltipsParent2.Rect
		StunShared.UI.EntryGroup`2<ProjectM.UI.TooltipEntry,ProjectM.UI.TooltipEntry/Data> entryGroup = new StunShared.UI.EntryGroup`2<ProjectM.UI.TooltipEntry,ProjectM.UI.TooltipEntry/Data>()

		entryGroup..ctor()
		_TooltipsParent2.TooltipEntries = entryGroup
		ProjectM.UI.TooltipsParent _TooltipsParent3 = this._TooltipsParent
		StunShared.UI.EntryGroup`2<ProjectM.UI.TooltipEntry,ProjectM.UI.TooltipEntry/Data> tooltipEntries = _TooltipsParent3.TooltipEntries
		System.Action`2<ProjectM.UI.TooltipEntry,ProjectM.UI.TooltipEntry/Data> <>9__3_1 = ProjectM.UI.TooltipsParentSystem/<>c.<>9__3_1

		if (<>9__3_1 == 0)
		    ProjectM.UI.TooltipsParentSystem/<>c <>c = ProjectM.UI.TooltipsParentSystem/<>c.<>9
		    System.Action`2<ProjectM.UI.TooltipEntry,ProjectM.UI.TooltipEntry/Data> action = new System.Action`2<ProjectM.UI.TooltipEntry,ProjectM.UI.TooltipEntry/Data>()

		    action..ctor(<>c, {'<OnUpdate>b__3_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.TooltipsParentSystem/<>c.<>9 = action
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant26 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant25

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant26' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TooltipsParentSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


