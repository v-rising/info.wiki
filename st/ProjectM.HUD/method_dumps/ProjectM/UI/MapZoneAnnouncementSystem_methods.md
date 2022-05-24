Type: MapZoneAnnouncementSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapZoneInfoElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant23
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Void OnUpdate()
		System.Int32 84 = 84
		ProjectM.UI.MapZoneHelperData _MapZoneHelperData = this._MapZoneHelperData
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_MapZoneHelperData, local6) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.UI.MapZoneHelperData mapZoneHelperData = this.GetMapZoneHelperData()
		    this._MapZoneHelperData = mapZoneHelperData
		    ProjectM.UI.MapZoneHelperData _MapZoneHelperData2 = this._MapZoneHelperData
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_MapZoneHelperData2, local12) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_18107BED3
            endif
		endif
        
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		System.Boolean hasLocalControlled = .HasLocalControlled

		if (hasLocalControlled == False)
            goto INSN_18107BED3
        endif

		System.Boolean hasLocalUser = .HasLocalUser

		if (hasLocalUser == False)
            goto INSN_18107BED3
        endif

		System.Boolean hasCamera = .HasCamera

		if (hasCamera == False)
            goto INSN_18107BED3
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		System.Boolean boolean3 = this.TryGetMapZoneDataForWorldPos()
		ProjectM.Terrain.MapZoneId _CurrentZone = this._CurrentZone

		ProjectM.Terrain.MapZoneId zoneId = .ZoneId

		[instruction error - managed method being called is null]

		ProjectM.Terrain.MapZoneId zoneId2 = .ZoneId
		System.Byte zoneIndex = zoneId2.ZoneIndex
		this._CurrentZone.ZoneIndex = zoneIndex

		INSN_18107BED3:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Void CreateAnnouncement(StunLocalization.LocalizationKey titleKey, StunLocalization.LocalizationKey textKey)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.BasicAnnouncement>()
		local5[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local5) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.UI.BasicAnnouncement>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Void StartShowInfo(ProjectM.Terrain.MapZoneData mapZoneData)
		ProjectM.PrefabGUID servantMissionAsset = mapZoneData.ServantMissionAsset
		  = mapZoneData.
		this._CurrentZoneData = constant1
		  = mapZoneData.
		this. = 
		  = mapZoneData.
		this. = constant1
		System.Single single = mapZoneData.Color.b
		this. = 
		this._CurrentZoneData.Color.b = single
		this._CurrentZoneData.ServantMissionAsset = servantMissionAsset

		Unity.Core.TimeData time = base.Time
		this._Show = True
		this._StartTime = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Void UpdateState()
		ProjectM.UI.MapZoneInfoElement _Element = this._Element

		if (this._Show != False)
		    UnityEngine.RectTransform contentRoot = _Element.ContentRoot

		    UnityEngine.GameObject gameObject = contentRoot.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.MapZoneInfoElement _Element2 = this._Element
		    LocalizedText nameText = _Element2.NameText
		    StunLocalization.LocalizationKey name = this._CurrentZoneData.Name

		    nameText.Set(name) //(LocalizationKey localizationKey)
		    ProjectM.UI.MapZoneInfoElement _Element3 = this._Element
		    LocalizedText descriptionText = _Element3.DescriptionText
		    StunLocalization.LocalizationKey description = this._CurrentZoneData.Description

		    descriptionText.Set(description) //(LocalizationKey localizationKey)

		    Unity.Core.TimeData time = base.Time
		    ProjectM.UI.MapZoneInfoElement _Element4 = this._Element
		    UnityEngine.CanvasGroup canvasGroup = _Element4.CanvasGroup
		    System.Single local19 =  / 1.5
		    System.Single local20 = local19 * -1

		    canvasGroup.alpha = local20
		    ulong local21 = 0
		    this._Show = False
		    return
		    UnityEngine.CanvasGroup canvasGroup2 = _Element4.CanvasGroup
		    System.Single local23 =  / 0.75
		    local20 = local23

		    canvasGroup2.alpha = local20
		    return
		endif
        
		UnityEngine.RectTransform contentRoot2 = _Element.ContentRoot

		UnityEngine.GameObject gameObject2 = contentRoot2.gameObject
		ulong local30 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local30) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	ProjectM.UI.MapZoneInfoElement GetElement()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local6 = 0

		.ScheduleTimeInitialize(this, local2) //(MapZoneAnnouncementSystem componentSystem, <>c__DisplayClass13_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetElement_LambdaJob0_entityQuery = this.<>GetElement_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetElement_LambdaJob0_profilerMarker = this.<>GetElement_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob0>(local6, <>GetElement_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local6) //(IntPtr markerPtr)

		if (constant18 == 0)

		    if (local14 != 0)
		        System.UInt32 local16 = local14 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local19 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(local2, local19) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_18107B253
            endif

		    [instruction error - managed method being called is null]
		    ulong local22 = 0

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob1>(local22, <>GetElement_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local22) //(IntPtr markerPtr)

		    if (constant37 != 0)
                goto INSN_18107B282
            endif

		    INSN_18107B253:
		    return local2
		endif
        

		INSN_18107B282:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	ProjectM.UI.MapZoneHelperData GetMapZoneHelperData()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize(this, local3) //(MapZoneAnnouncementSystem componentSystem, <>c__DisplayClass14_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>GetMapZoneHelperData_LambdaJob0_entityQuery = this.<>GetMapZoneHelperData_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetMapZoneHelperData_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>GetMapZoneHelperData_LambdaJob0_profilerMarker = this.<>GetMapZoneHelperData_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetMapZoneHelperData_LambdaJob0>(local7, <>GetMapZoneHelperData_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant14 == 0)

		    [instruction error - managed method being called is null]
		    return local3
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Boolean TryGetMapZoneDataForWorldPos(Unity.Mathematics.float2 worldPos, ProjectM.Terrain.MapZoneData& mapZoneId, Unity.Entities.Entity& mapZoneEntity)
		. = 18446744073709551614
		ulong local6 = 0
		System.Int32 108 = 108
		ulong local8 = 0

		[instruction error - managed method being called is null]
		System.Int32 84 = 84

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local6) //(MapZoneAnnouncementSystem componentSystem, <>c__DisplayClass15_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TryGetMapZoneDataForWorldPos_LambdaJob0_entityQuery = this.<>TryGetMapZoneDataForWorldPos_LambdaJob0_entityQuery
		ulong local18 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TryGetMapZoneDataForWorldPos_LambdaJob0_profilerMarker = this.<>TryGetMapZoneDataForWorldPos_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (<>TryGetMapZoneDataForWorldPos_LambdaJob0_entityQuery != 0)
            goto INSN_18107C144
        endif

		.WriteToDisplayClass(local6) //(<>c__DisplayClass15_0& displayClass)
		return local6

		INSN_18107C144:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MapZoneInfoElement>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>GetElement_LambdaJob0_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetElement_LambdaJob0", {'constant41' (constant value of type System.UInt16)}, local13, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetElement_LambdaJob0_profilerMarker = intPtr
		System.Int64 local17 = 1
		Unity.Entities.EntityQueryDesc[] local18 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local18[0] = entityQueryDesc2
		System.Int64 local21 = 1
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local22[0] = componentType2
		entityQueryDesc2.All = local22

		[instruction error - managed method being called is null]
		this.<>GetElement_LambdaJob1_entityQuery = constant57
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local27 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local27, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetElement_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant63 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetElement_LambdaJob1", {'constant63' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetElement_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local31 = 1
		Unity.Entities.EntityQueryDesc[] local32 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local32[0] = entityQueryDesc3
		System.Int64 local35 = 1
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local36[0] = componentType3
		entityQueryDesc3.All = local36

		[instruction error - managed method being called is null]
		this.<>GetMapZoneHelperData_LambdaJob0_entityQuery = constant79
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local41 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local41, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_GetMapZoneHelperData_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local42 = 0
		ulong local43 = 0
		System.Int32 constant85 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetMapZoneHelperData_LambdaJob0", {'constant85' (constant value of type System.UInt16)}, local42, local43) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetMapZoneHelperData_LambdaJob0_profilerMarker = intPtr3
		System.Int64 local45 = 1
		Unity.Entities.EntityQueryDesc[] local46 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local46[0] = entityQueryDesc4
		System.Int64 local49 = 2
		Unity.Entities.ComponentType[] local50 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local50[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local50[1] = componentType5
		entityQueryDesc4.All = local50

		[instruction error - managed method being called is null]
		this.<>TryGetMapZoneDataForWorldPos_LambdaJob0_entityQuery = constant104
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local56 = 0

		jobChunkRunWithoutJobSystemDelegate4..ctor(local56, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local60 = 0
		ulong local61 = 0
		System.Int32 constant114 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TryGetMapZoneDataForWorldPos_LambdaJob0", {'constant114' (constant value of type System.UInt16)}, local60, local61) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TryGetMapZoneDataForWorldPos_LambdaJob0_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetElement_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.MapZoneInfoElement>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetElement_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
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



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetMapZoneHelperData_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTryGetMapZoneDataForWorldPos_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZoneData>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.MapZonePolygonVertexElement>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem
	static System.Void Initialize$<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0_RunWithoutJobSystem_00000ED5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


