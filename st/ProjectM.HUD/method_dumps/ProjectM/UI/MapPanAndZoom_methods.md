Type: MapPanAndZoom


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapPanAndZoom
	System.Void UnityEngine.EventSystems.IBeginDragHandler.OnBeginDrag(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<UnityEngine.EventSystems.PointerEventData> onBeginDrag = this.OnBeginDrag

		if (onBeginDrag == 0)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent

		    UnityEngine.GameObject gameObject = parent.gameObject
		    UnityEngine.EventSystems.ExecuteEvents/EventFunction`1<UnityEngine.EventSystems.IBeginDragHandler> s_BeginDragHandler = UnityEngine.EventSystems.ExecuteEvents.s_BeginDragHandler

		    UnityEngine.GameObject gameObject2 = UnityEngine.EventSystems.ExecuteEvents.ExecuteHierarchy<UnityEngine.EventSystems.IBeginDragHandler>(gameObject, eventData, s_BeginDragHandler) //(GameObject root, BaseEventData eventData, EventFunction`1 callbackFunction)
		    return
		endif
        

		onBeginDrag.Invoke(eventData) //(T obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapPanAndZoom
	System.Void UnityEngine.EventSystems.IDragHandler.OnDrag(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<UnityEngine.EventSystems.PointerEventData> onDrag = this.OnDrag

		if (onDrag == 0)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent

		    UnityEngine.GameObject gameObject = parent.gameObject
		    UnityEngine.EventSystems.ExecuteEvents/EventFunction`1<UnityEngine.EventSystems.IDragHandler> s_DragHandler = UnityEngine.EventSystems.ExecuteEvents.s_DragHandler

		    UnityEngine.GameObject gameObject2 = UnityEngine.EventSystems.ExecuteEvents.ExecuteHierarchy<UnityEngine.EventSystems.IDragHandler>(gameObject, eventData, s_DragHandler) //(GameObject root, BaseEventData eventData, EventFunction`1 callbackFunction)
		    return
		endif
        

		onDrag.Invoke(eventData) //(T obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapPanAndZoom
	System.Void UnityEngine.EventSystems.IEndDragHandler.OnEndDrag(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<UnityEngine.EventSystems.PointerEventData> onEndDrag = this.OnEndDrag

		if (onEndDrag == 0)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent

		    UnityEngine.GameObject gameObject = parent.gameObject
		    UnityEngine.EventSystems.ExecuteEvents/EventFunction`1<UnityEngine.EventSystems.IEndDragHandler> s_EndDragHandler = UnityEngine.EventSystems.ExecuteEvents.s_EndDragHandler

		    UnityEngine.GameObject gameObject2 = UnityEngine.EventSystems.ExecuteEvents.ExecuteHierarchy<UnityEngine.EventSystems.IEndDragHandler>(gameObject, eventData, s_EndDragHandler) //(GameObject root, BaseEventData eventData, EventFunction`1 callbackFunction)
		    return
		endif
        

		onEndDrag.Invoke(eventData) //(T obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapPanAndZoom
	System.Void UnityEngine.EventSystems.IScrollHandler.OnScroll(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<UnityEngine.EventSystems.PointerEventData> onScroll = this.OnScroll

		if (onScroll == 0)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent

		    UnityEngine.GameObject gameObject = parent.gameObject
		    UnityEngine.EventSystems.ExecuteEvents/EventFunction`1<UnityEngine.EventSystems.IScrollHandler> s_ScrollHandler = UnityEngine.EventSystems.ExecuteEvents.s_ScrollHandler

		    UnityEngine.GameObject gameObject2 = UnityEngine.EventSystems.ExecuteEvents.ExecuteHierarchy<UnityEngine.EventSystems.IScrollHandler>(gameObject, eventData, s_ScrollHandler) //(GameObject root, BaseEventData eventData, EventFunction`1 callbackFunction)
		    return
		endif
        

		onScroll.Invoke(eventData) //(T obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapPanAndZoom
	System.Void UnityEngine.EventSystems.IPointerClickHandler.OnPointerClick(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<UnityEngine.EventSystems.PointerEventData> onClick = this.OnClick

		if (onClick == 0)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent

		    UnityEngine.GameObject gameObject = parent.gameObject
		    UnityEngine.EventSystems.ExecuteEvents/EventFunction`1<UnityEngine.EventSystems.IPointerClickHandler> s_PointerClickHandler = UnityEngine.EventSystems.ExecuteEvents.s_PointerClickHandler

		    UnityEngine.GameObject gameObject2 = UnityEngine.EventSystems.ExecuteEvents.ExecuteHierarchy<UnityEngine.EventSystems.IPointerClickHandler>(gameObject, eventData, s_PointerClickHandler) //(GameObject root, BaseEventData eventData, EventFunction`1 callbackFunction)
		    return
		endif
        

		onClick.Invoke(eventData) //(T obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapPanAndZoom
	System.Void .ctor()

		base..ctor()
		return


