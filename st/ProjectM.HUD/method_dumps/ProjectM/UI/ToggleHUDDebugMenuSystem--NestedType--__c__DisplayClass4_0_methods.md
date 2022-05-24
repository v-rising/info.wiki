Type: <>c__DisplayClass4_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ToggleHUDDebugMenuSystem/<>c__DisplayClass4_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ToggleHUDDebugMenuSystem/<>c__DisplayClass4_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvas)
		this.canvasBase = canvas



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ToggleHUDDebugMenuSystem/<>c__DisplayClass4_0
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, ProjectM.UI.ToggleDebugMenuEvent& viewEvent)
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this2 = this.<>4__this
		Unity.Entities.Entity _CurrentDebugMenuEntity = <>4__this2._CurrentDebugMenuEntity
		ulong local10 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (entityManager != 0)
		    ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this3.EntityManager
		    ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this4 = this.<>4__this
		    Unity.Entities.Entity _CurrentDebugMenuEntity2 = <>4__this4._CurrentDebugMenuEntity

		    .DestroyEntity(_CurrentDebugMenuEntity2) //(Entity entity)
		endif
        
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this5 = this.<>4__this
		ProjectM.UI.HUDMenu _CurrentDebugMenu = <>4__this5._CurrentDebugMenu
		ulong local21 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_CurrentDebugMenu, local21) //(Object x, Object y)

		if (boolean == False)
            goto INSN_180669C93
        endif
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this6 = this.<>4__this
		ProjectM.UI.HUDMenu _CurrentDebugMenu2 = <>4__this6._CurrentDebugMenu

		UnityEngine.GameObject gameObject = _CurrentDebugMenu2.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf == False)
            goto INSN_180669C93
        endif
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this7 = this.<>4__this
		ulong local30 = 0
		ProjectM.UI.HUDMenu _CurrentDebugMenu3 = <>4__this7._CurrentDebugMenu

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.HUDMenu>(_CurrentDebugMenu3, local30) //(T behaviour, Boolean isActive)
		return

		INSN_180669C93:
		ProjectM.UI.UICanvasBase canvasBase = this.canvasBase
		ProjectM.UI.HUDMenu debugMenuPrefab = canvasBase.DebugMenuPrefab
		ulong local35 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(debugMenuPrefab, local35) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180669C83
        endif
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this8 = this.<>4__this
		ProjectM.UI.HUDMenu _CurrentDebugMenu4 = <>4__this8._CurrentDebugMenu
		ulong local40 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_CurrentDebugMenu4, local40) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_180669D47
        endif
		ProjectM.UI.UICanvasBase canvasBase2 = this.canvasBase
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this9 = this.<>4__this
		UnityEngine.RectTransform hUDDebugMenuParent = canvasBase2.HUDDebugMenuParent

		ProjectM.UI.HUDMenu hUDMenu = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.HUDMenu>(debugMenuPrefab, hUDDebugMenuParent) //(T prefab, RectTransform anchor)
		<>4__this9._CurrentDebugMenu = hUDMenu

		INSN_180669D47:
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this10 = this.<>4__this
		ProjectM.UI.HUDMenu _CurrentDebugMenu5 = <>4__this10._CurrentDebugMenu

		Unity.Entities.EntityManager entityManager3 = <>4__this10.EntityManager

		Unity.Entities.Entity entity = _CurrentDebugMenu5.CreateEntity(entityManager3) //(EntityManager entityManager)
		<>4__this10._CurrentDebugMenuEntity = entity
		ProjectM.UI.ToggleHUDDebugMenuSystem <>4__this11 = this.<>4__this
		throw new System.NullReferenceException()


