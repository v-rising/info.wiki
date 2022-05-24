Type: UICanvasSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._DisableUISettingsAccessor = constant12

		UnityEngine.Shader.SetGlobalFloat("g_UIZOffset", 1) //(String name, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void OnDestroy()

		.Dispose()
		ulong local2 = 0

		UnityEngine.Shader.SetGlobalFloat("g_UIZOffset", local2) //(String name, Single value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void OnUpdate()
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/UIComponents uIComponents = _UIDataSystem.UI

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    ProjectM.UI.UIDataSystem _UIDataSystem2 = this._UIDataSystem
		    ProjectM.UI.UIDataSystem/UIComponents uIComponents2 = _UIDataSystem2.UI

		    this.UpdateHideIfDisabled()

		    System.Single fadeToBlackAlpha = this.GetFadeToBlackAlpha()
		      = uIComponents2.

		    System.Single alpha = this.alpha

		    if (this != 0)
		          = uIComponents2.

		        this.alpha = fadeToBlackAlpha
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void UpdateHideIfDisabled(ProjectM.UI.UICanvasBase canvas)

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)

		    ProjectM.UI.DisableUISettingsSingleton disableUISettingsSingleton = ProjectM.UI.DisableUISettingsSingleton.CreateFromPlayerSettings()
		else

		    T singleton = .GetSingleton()
		endif
        
		  = .
		  = .
		UnityEngine.RectTransform hUDParent = canvas.HUDParent

		UnityEngine.GameObject gameObject = hUDParent.gameObject
		System.Boolean local10 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject, local10) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform characterHUDs = canvas.CharacterHUDs

		UnityEngine.GameObject gameObject2 = characterHUDs.gameObject
		System.Boolean local15 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local15) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform hUDMinimapParent = canvas.HUDMinimapParent

		UnityEngine.GameObject gameObject3 = hUDMinimapParent.gameObject
		System.Boolean local20 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local20) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform hUDEdgeIconsParent = canvas.HUDEdgeIconsParent

		UnityEngine.GameObject gameObject4 = hUDEdgeIconsParent.gameObject
		System.Boolean local25 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject4, local25) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform hUDAchievementsParent = canvas.HUDAchievementsParent

		UnityEngine.GameObject gameObject5 = hUDAchievementsParent.gameObject
		System.Boolean local30 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local30) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform hUDClanParent = canvas.HUDClanParent

		UnityEngine.GameObject gameObject6 = hUDClanParent.gameObject
		System.Boolean local35 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject6, local35) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform hUDReplayParent = canvas.HUDReplayParent

		UnityEngine.GameObject gameObject7 = hUDReplayParent.gameObject
		System.Boolean local40 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject7, local40) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform sCTParent = canvas.SCTParent

		UnityEngine.GameObject gameObject8 = sCTParent.gameObject
		System.Boolean local45 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject8, local45) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform debugLogsParent = canvas.DebugLogsParent

		UnityEngine.GameObject gameObject9 = debugLogsParent.gameObject
		System.Boolean local50 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject9, local50) //(GameObject gameObject, Boolean isActive)
		UnityEngine.RectTransform hUDLinksParent = canvas.HUDLinksParent

		UnityEngine.GameObject gameObject10 = hUDLinksParent.gameObject
		System.Boolean local55 =  == 0

		StunShared.UI.UIHelper.SetActive(gameObject10, local55) //(GameObject gameObject, Boolean isActive)
		UnityEngine.CanvasGroup _HudMenusCanvas = this._HudMenusCanvas
		ulong local59 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_HudMenusCanvas, local59) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180FCE070
        endif
		UnityEngine.RectTransform hUDMenuParent = canvas.HUDMenuParent

		UnityEngine.CanvasGroup component = hUDMenuParent.GetComponent<UnityEngine.CanvasGroup>()
		this._HudMenusCanvas = component

		INSN_180FCE070:
		ulong local64 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(canvas, local64) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_180FCE0C6
        endif

		if ( == 0)
            goto INSN_180FCE0B1
        endif

		INSN_180FCE0B1:

		canvas.alpha = 1

		INSN_180FCE0C6:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void UpdateFadeToBlackAlpha(ProjectM.UI.UICanvasBase canvas)

		System.Single fadeToBlackAlpha = this.GetFadeToBlackAlpha()
		UnityEngine.CanvasGroup fadeToBlack = canvas.FadeToBlack

		System.Single alpha = fadeToBlack.alpha

		if (fadeToBlack != 0)
		    UnityEngine.CanvasGroup fadeToBlack2 = canvas.FadeToBlack

		    fadeToBlack2.alpha = fadeToBlackAlpha
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Single GetFadeToBlackAlpha()
		System.Int32 120 = 120
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem
		ProjectM.UI.UIDataSystem/LocalUserData localUser = _UIDataSystem.LocalUser
		Unity.Entities.Entity controlledEntity = _UIDataSystem.LocalUser.ControlledEntity
		Unity.Mathematics.float3 characterPosition = _UIDataSystem.LocalUser.CharacterPosition
		  = _UIDataSystem.
		System.Single single = _UIDataSystem.LocalUser.ControlledPosition.y
		  = _UIDataSystem.
		  = _UIDataSystem.
		  = _UIDataSystem.

		System.Boolean hasLocalUser = .HasLocalUser
		ulong local13 = 0

		if (hasLocalUser != False)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>GetFadeToBlack_entityQuery = this.<>GetFadeToBlack_entityQuery
		    ulong local21 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>GetFadeToBlack_profilerMarker = this.<>GetFadeToBlack_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant21 != 0)
                goto INSN_180FCD6FC
            endif

		    .WriteToDisplayClass()
		endif
        
		return local13
		throw new System.NullReferenceException()

		INSN_180FCD6FC:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void ApplyHideUISetting(System.Boolean hideUI, UnityEngine.GameObject gameObject)

		StunShared.UI.UIHelper.SetActive(gameObject, hideUI) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.FadeToBlack>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>GetFadeToBlack_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.UICanvasSystem/ProjectM.UI.<>c__DisplayClass_GetFadeToBlack.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("GetFadeToBlack", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>GetFadeToBlack_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForGetFadeToBlack_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.FadeToBlack>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UICanvasSystem
	static System.Void Initialize$<>c__DisplayClass_GetFadeToBlack_RunWithoutJobSystem_00001412$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


