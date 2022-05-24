Type: <>c__DisplayClass9_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem/<>c__DisplayClass9_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem/<>c__DisplayClass9_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvas)
		this.canvasBase = canvas



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OpenHUDMenuSystem/<>c__DisplayClass9_0
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, ProjectM.UI.OpenMenuEvent& viewEvent)
		ulong local4 = 0
		ulong local5 = 0
		ProjectM.UI.UICanvasBase canvasBase = this.canvasBase
		System.Collections.Generic.List`1<ProjectM.UI.HUDMenuMapping> hUDMenus = canvasBase.HUDMenus

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == constant20)
		    else
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_18102B8AA
            endif
		      = local5.

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 == False)
                goto INSN_18102B6CD
            endif
		      = local13.

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.HUDMenu>()

		    INSN_18102B6CD:
		      = local13.
		    ulong local18 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean2 == False)
                goto INSN_18102B72E
            endif
		    ulong local20 = 0

		    Unity.Entities.EntityManager entityManager = local13.EntityManager
		      = local20.

		    .DestroyEntity(local20) //(Entity entity)

		    INSN_18102B72E:
		    ulong local23 = 0
		    ulong local24 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(local5, local24) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_18102B859
            endif
		      = local23.
		    local23 += 64

		    System.Boolean boolean4 = local5.TryGetValue(local24, local23) //(TKey key, TValue& value)

		    if (boolean4 != False)
                goto INSN_18102B7FB
            endif
		      = local24.

		    ProjectM.UI.HUDMenu hUDMenu = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.HUDMenu>(local5, local24) //(T prefab, RectTransform anchor)
		    local5.m_value = hUDMenu
		    throw new System.NullReferenceException()

		    INSN_18102B7FB:
		      = local13.

		    Unity.Entities.EntityManager entityManager2 = local13.EntityManager

		    Unity.Entities.Entity entity = local5.CreateEntity(entityManager2) //(EntityManager entityManager)
		    local13. = entity
		    System.Int64 local33 = 1
		      = local5.

		    StunShared.UI.UIHelper.SetActive<ProjectM.UI.HUDMenu>(local5, local33) //(T behaviour, Boolean isActive)

		    INSN_18102B859:
		    local5. = entity

		    Unity.Entities.EntityManager entityManager3 = local5.EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()

		    INSN_18102B8AA:


