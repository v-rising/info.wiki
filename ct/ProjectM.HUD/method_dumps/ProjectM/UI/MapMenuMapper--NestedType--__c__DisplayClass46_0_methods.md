Type: <>c__DisplayClass46_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0
	System.Void <OnUpdate>b__0(UnityEngine.EventSystems.PointerEventData eventData)

		if (eventData.<button>k__BackingField == 0)
		    ProjectM.UI.MapMenuMapper <>4__this = this.<>4__this
		    UnityEngine.Vector2 delta = eventData.<delta>k__BackingField
		    System.Single single = eventData.<delta>k__BackingField.y
		    UnityEngine.Canvas _Canvas = <>4__this._Canvas

		    System.Single scaleFactor = _Canvas.scaleFactor
		    <>4__this._PanAdjust = delta
		    <>4__this._PanAdjust.y = single
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0
	System.Void <OnUpdate>b__1(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero
		ulong local4 = 0

		UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero
		ProjectM.UI.MapMenuMapper <>4__this = this.<>4__this
		ProjectM.UI.MapMenu _MapMenu = <>4__this._MapMenu
		ProjectM.UI.MapPanAndZoom panAndZoom = _MapMenu.PanAndZoom

		UnityEngine.RectTransform component = panAndZoom.GetComponent<UnityEngine.RectTransform>()
		ulong local11 = 0

		UnityEngine.Camera current = UnityEngine.Camera.current
		ulong local14 = 0

		System.Boolean boolean = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()

		if (boolean != False)

		    UnityEngine.Vector2 sizeDelta = component.sizeDelta

		    UnityEngine.Vector2 sizeDelta2 = component.sizeDelta
		endif
        
		System.Single single = eventData.<scrollDelta>k__BackingField.y
		System.Single local21 = single * 0.125
		ProjectM.UI.MapMenuMapper <>4__this2 = this.<>4__this
		<>4__this2._ZoomAdjustData = local21
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0
	System.Void <OnUpdate>b__2(UnityEngine.EventSystems.PointerEventData eventData)
		ulong local2 = 0
		UnityEngine.EventSystems.PointerEventData/InputButton button = eventData.<button>k__BackingField

		if (button == 0)

		    if (eventData.<dragging>k__BackingField == local2)

		        [instruction error - managed method being called is null]

		        if (button != 0)

		            [instruction error - managed method being called is null]

		            if (button != 0)
		                ProjectM.UI.MapMenuMapper <>4__this = this.<>4__this
		                ProjectM.UI.MapMenu _MapMenu = <>4__this._MapMenu
		                ProjectM.UI.MapPanAndZoom panAndZoom = _MapMenu.PanAndZoom

		                UnityEngine.RectTransform component = panAndZoom.GetComponent<UnityEngine.RectTransform>()
		                ulong local11 = 0

		                UnityEngine.Camera current = UnityEngine.Camera.current

		                System.Boolean boolean = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()

		                if (boolean != False)
		                    ProjectM.UI.MapMenuMapper <>4__this2 = this.<>4__this

		                    [instruction error - managed method being called is null]

		                    UnityEngine.Vector3 worldPositionFromAnchoredPosition = ProjectM.MapUtils.GetWorldPositionFromAnchoredPosition()
		                    ProjectM.UI.MapMenuMapper <>4__this3 = this.<>4__this
		                    ulong local25 = 0

		                    Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager

		                    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.PlayerTeleportDebugEvent>(entityManager, local25) //(EntityManager entityManager, T eventData)
		                endif
                        
		                return
		            endif
                    

		            if (button == 1)

		                if (eventData.<dragging>k__BackingField == local2)

		                    [instruction error - managed method being called is null]

		                    if (button == 0)
                                goto INSN_181D67038
                            endif

		                    [instruction error - managed method being called is null]

		                    if (button == 0)
                                goto INSN_181D67038
                            endif
		                    ProjectM.UI.MapMenuMapper <>4__this4 = this.<>4__this
		                    ProjectM.UI.MapMenu _MapMenu2 = <>4__this4._MapMenu
		                    ProjectM.UI.MapPanAndZoom panAndZoom2 = _MapMenu2.PanAndZoom

		                    UnityEngine.RectTransform component2 = panAndZoom2.GetComponent<UnityEngine.RectTransform>()
		                    ulong local35 = 0

		                    UnityEngine.Camera current2 = UnityEngine.Camera.current

		                    System.Boolean boolean2 = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()

		                    if (boolean2 != False)
		                        ProjectM.UI.MapMenuMapper <>4__this5 = this.<>4__this

		                        [instruction error - managed method being called is null]

		                        UnityEngine.Vector3 worldPositionFromAnchoredPosition2 = ProjectM.MapUtils.GetWorldPositionFromAnchoredPosition()
		                        ProjectM.UI.MapMenuMapper <>4__this6 = this.<>4__this
		                        ulong local49 = 0

		                        Unity.Entities.EntityManager entityManager2 = <>4__this6.EntityManager

		                        Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.UnlockRegionDebugEvent>(entityManager2, local49) //(EntityManager entityManager, T eventData)

		                        INSN_181D67038:
		                        ProjectM.UI.MapMenuMapper <>4__this7 = this.<>4__this

		                        if (<>4__this7._MenuMode == local2)
		                            ProjectM.UI.MapMenu _MapMenu3 = <>4__this7._MapMenu
		                            ProjectM.UI.MapPanAndZoom panAndZoom3 = _MapMenu3.PanAndZoom

		                            UnityEngine.RectTransform component3 = panAndZoom3.GetComponent<UnityEngine.RectTransform>()
		                              = current2.
		                            ulong local56 = 0
		                              = current2.

		                            UnityEngine.Camera current3 = UnityEngine.Camera.current

		                            System.Boolean boolean3 = UnityEngine.RectTransformUtility.ScreenPointToLocalPointInRectangle()

		                            if (boolean3 != False)
		                                ProjectM.UI.MapMenuMapper <>4__this8 = this.<>4__this

		                                [instruction error - managed method being called is null]

		                                UnityEngine.Vector3 worldPositionFromAnchoredPosition3 = ProjectM.MapUtils.GetWorldPositionFromAnchoredPosition()
		                                ProjectM.UI.MapMenuMapper <>4__this9 = this.<>4__this
		                                ulong local69 = 0

		                                Unity.Entities.EntityManager entityManager3 = <>4__this9.EntityManager

		                                Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.Network.SetMapMarkerEvent>(entityManager3, local69) //(EntityManager entityManager, T eventData)
		                                ProjectM.UI.MapMenuMapper <>4__this10 = this.<>4__this
		                                ProjectM.UI.MapMenu _MapMenu4 = <>4__this10._MapMenu
		                                ProjectM.UISoundType placeMarkerSound = _MapMenu4.PlaceMarkerSound
		                                ProjectM.UISoundMapping mapSoundMapping = _MapMenu4.MapSoundMapping

		                                ProjectM.Audio.UIAudio.Play(mapSoundMapping, placeMarkerSound) //(UISoundMapping soundMapping, UISoundType soundType)
		                                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0
	System.Void <OnUpdate>b__4(ProjectM.SpawnLocationSelector& spawnLocationSelector, ProjectM.Network.NetworkId& networkId)
		ulong local3 = 0

		LambdaForEachDescriptionConstructionMethods.ThrowCodeGenInvalidMethodCalledException()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0
	System.Void <OnUpdate>b__10()
		ProjectM.UI.MapMenuMapper <>4__this = this.<>4__this

		<>4__this.DeleteCustomMapMarker()
		return
		throw new System.NullReferenceException()


