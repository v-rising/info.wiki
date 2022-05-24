Type: HudDrawer


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.HudDrawer
	System.Void Update(UnityEngine.Camera camera)
		. = 18446744073709551614
		System.Int32 104 = 104
		System.Int32 88 = 88
		System.Int32 96 = 96
		System.Int32 104 = 104
		System.Int32 88 = 88
		ulong local7 = 0
		ulong local8 = 0
		UnityEngine.Canvas _Canvas = this._Canvas
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Canvas, local11) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		    gameObject..ctor("DebugCanvas") //(String name)

		    UnityEngine.Transform transform = gameObject.transform

		    UnityEngine.Transform transform2 = camera.transform

		    transform.parent = transform2

		    UnityEngine.Canvas canvas = gameObject.AddComponent<UnityEngine.Canvas>()
		    this._Canvas = canvas
		    UnityEngine.Canvas _Canvas2 = this._Canvas
		    ulong local23 = 0

		    _Canvas2.renderMode = local23
		    System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/FreeText> _TextPool = this._TextPool

		    _TextPool.Clear()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/UsedText> _UsedTexts = this._UsedTexts

		    _UsedTexts.Clear()
		    System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/OneShotString> _OneShotStrings = this._OneShotStrings

		    _OneShotStrings.Clear()
		endif
        
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/UsedText> _UsedTexts2 = this._UsedTexts

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		  = enumerator.
		  = enumerator.
		  = enumerator.

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1818A01DD
        endif

		this.ReturnToPool()

		INSN_1818A01DD:
		local8 += 1
		ulong local36 = 0

		.Dispose()

		if (local8 != 0)
            goto INSN_1818A10A1
        endif

		if (local8 == 0)
            goto INSN_1818A026E
        endif
		System.Int32 -1 = 4294967295

		INSN_1818A026E:

		.Clear()
		ulong local39 = 0
		ulong local40 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		if (-1 == 0)

		    if (-1 != 0)

		        if (-1 != 2)
                    goto INSN_1818A054E
                endif
		        ulong local41 = 0

		        System.Int32 width = UnityEngine.Screen.width
		        ulong local43 = 0

		        System.Int32 height = UnityEngine.Screen.height
		    else

		        UnityEngine.Vector3 vector3 = .WorldToScreenPoint()
		        System.Single single = vector3.z

		        if (local39 > )
                    goto INSN_1818A0729
                endif
		    endif
            

		    single.set_Item()

		    INSN_1818A054E:
		    System.Int64 local51 = 32

		    if (local36 >= vector3)
                goto INSN_1818A06D4
            endif
		    ulong local52 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    [instruction error - managed method being called is null]

		    if (vector3 != 0)
                goto INSN_1818A05B6
            endif
		    local36 += 1
		    local36 += 1
		    local51 += 16

		    INSN_1818A05B6:
		    ulong local54 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 2 = 2
		     += 2

		    .Add()

		    .RemoveAt(local36) //(Int32 index)
		else

		    local40.Add()
		endif
        

		INSN_1818A0729:
		local36 += 1
		local36 += 80
		endwhile
    

		.Clear()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		T current2 = enumerator2.current
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
        goto INSN_1818A0A8E
    endif
		  = local36.

		UnityEngine.UI.Text text = .AllocateNewText()

		if (text != 0)
        goto INSN_1818A084E
    endif
		ulong local70 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1818A084E:
		System.IntPtr m_CachedPtr = text.m_CachedPtr
		  = m_CachedPtr.
		ulong local72 = 0

		local70.RemoveAt(local72) //(Int32 index)

		if (m_CachedPtr != 0)
        goto INSN_1818A0964
    endif

		.Add(current2) //(T item)

		INSN_1818A0964:

		UnityEngine.CanvasRenderer component = text.GetComponent<UnityEngine.CanvasRenderer>()
		ulong local76 = 0

		System.Single time = UnityEngine.Time.time

		local76.Add(current2) //(T item)

		INSN_1818A0A8E:
		local38 += 1

		.Dispose()

		if (local37 != 0)
        goto INSN_1818A1108
    endif

		if (local38 == 0)
        goto INSN_1818A0B02
    endif
		System.Int32 local80 = local38 - 1

		INSN_1818A0B02:

		local80.Clear()

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		T current3 = enumerator3.current
		  = enumerator3.
		  = enumerator3.
		  = enumerator3.
		  = enumerator3.

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
        goto INSN_1818A0C21
    endif

		ProjectM.StunDebug.HudDrawer.ActivateAndSetData()

		INSN_1818A0C21:
		local80 += 1
		ulong local89 = 0

		.Dispose()

		if (local37 != 0)
        goto INSN_1818A1113
    endif

		if (local80 == 0)
        goto INSN_1818A0C8E
    endif
		System.Int32 local90 = local80 - 1
		local80 = local90
		if ( == 809) local80 = local90

		INSN_1818A0C8E:
		  = local80.
		System.Int64 local91 = -1 * 104
		ulong local92 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local80.
		ulong local93 = 0

		System.Single time2 = UnityEngine.Time.time

		if (time2 > current2)
        goto INSN_1818A0EFE
    endif

		if (constant180 == 0)
        goto INSN_1818A0DCB
    endif

		if (constant180 != 2)
        goto INSN_1818A0DA2
    endif
		ulong local95 = 0

		System.Int32 width2 = UnityEngine.Screen.width
		local80 = width2
		ulong local97 = 0

		System.Int32 height2 = UnityEngine.Screen.height

		INSN_1818A0DA2:

		INSN_1818A0DCB:

		UnityEngine.Vector3 vector32 = .WorldToScreenPoint()
		System.Single single2 = vector32.z

		if (local89 > )
        goto INSN_1818A0EDF
    endif

		ProjectM.StunDebug.HudDrawer.ActivateAndSetData()

		.SetAlpha(1) //(Single alpha)

		INSN_1818A0EDF:

		.SetAlpha(local89) //(Single alpha)

		INSN_1818A0EFE:

		.ReturnToPool()

		.RemoveAt(-1) //(Int32 index)

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()
		T current4 = enumerator4.current

		System.Boolean boolean5 = .MoveNext()

		if (boolean5 == False)
        goto INSN_1818A1006
    endif

		UnityEngine.GameObject gameObject2 = .gameObject

		System.Boolean activeSelf = gameObject2.activeSelf

		if (activeSelf == False)
        goto INSN_1818A0F80
    endif

		UnityEngine.GameObject gameObject3 = .gameObject
		ulong local120 = 0

		gameObject3.SetActive(local120) //(Boolean value)

		INSN_1818A1006:

		.Dispose()

		if (local37 != 0)
        goto INSN_1818A1151
    endif
		return
		throw new System.NullReferenceException()

		INSN_1818A10A1:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.HudDrawer
	static System.Void ActivateAndSetData(UnityEngine.UI.Text textComponent, ProjectM.StunDebug.HudDrawer/StringData& stringData)

		UnityEngine.GameObject gameObject = textComponent.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf == False)

		    UnityEngine.GameObject gameObject2 = textComponent.gameObject

		    gameObject2.SetActive(True) //(Boolean value)
		endif
        
		System.Int32 fontSize = stringData.FontSize

		textComponent.fontSize = fontSize

		UnityEngine.RectTransform rectTransform = textComponent.rectTransform
		UnityEngine.Vector2 pivot = stringData.Pivot
		System.Single single = stringData.Pivot.y

		rectTransform.pivot = pivot
		System.String string = stringData.String

		textComponent.text = string
		UnityEngine.Color color = stringData.Color

		textComponent.color = color

		UnityEngine.RectTransform rectTransform2 = textComponent.rectTransform
		  = stringData.

		rectTransform2.set_anchoredPosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.HudDrawer
	System.Void ReturnToPool(UnityEngine.UI.Text textComponent)
		ulong local2 = 0

		UnityEngine.CanvasRenderer canvasRenderer = textComponent.canvasRenderer

		canvasRenderer.SetAlpha(1) //(Single alpha)

		System.String text = textComponent.text
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/FreeText> _TextPool = this._TextPool

		_TextPool.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.HudDrawer
	UnityEngine.UI.Text AllocateNewText()
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("DebugString") //(String name)

		UnityEngine.UI.ContentSizeFitter contentSizeFitter = gameObject.AddComponent<UnityEngine.UI.ContentSizeFitter>()
		System.Int32 2 = 2

		contentSizeFitter.horizontalFit = 2
		System.Int32 2 = 2

		contentSizeFitter.verticalFit = 2

		UnityEngine.UI.Text text = gameObject.AddComponent<UnityEngine.UI.Text>()

		UnityEngine.Font builtinResource = UnityEngine.Resources.GetBuiltinResource<UnityEngine.Font>("Arial.ttf") //(String path)

		text.font = builtinResource

		UnityEngine.RectTransform rectTransform = text.rectTransform
		UnityEngine.Canvas _Canvas = this._Canvas

		UnityEngine.RectTransform component = _Canvas.GetComponent<UnityEngine.RectTransform>()

		rectTransform.parentInternal = component

		UnityEngine.RectTransform rectTransform2 = text.rectTransform
		ulong local16 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		rectTransform2.anchorMin = zero

		UnityEngine.RectTransform rectTransform3 = text.rectTransform
		ulong local21 = 0

		UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero

		rectTransform3.anchorMax = zero2
		return text
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.HudDrawer
	System.Void DrawString(UnityEngine.Vector3 position, System.String text, UnityEngine.Color color, ProjectM.StunDebug.HudDrawer/ViewSpace viewSpace, System.Int32 fontSize, System.Nullable`1<UnityEngine.Vector2> pivot)
		System.Single single = position.z

		UnityEngine.Vector2 value = .get_Value()
		  = value.

		UnityEngine.Vector2 value2 = .Value
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData> _StringsToDraw = this._StringsToDraw

		_StringsToDraw.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.HudDrawer
	System.Void DrawStringOneShot(UnityEngine.Vector3 position, UnityEngine.Vector3 velocity, System.String text, UnityEngine.Color color, System.Single lifetime, ProjectM.StunDebug.HudDrawer/ViewSpace viewSpace, System.Int32 fontSize, System.Nullable`1<UnityEngine.Vector2> pivot)

		UnityEngine.Vector2 value = .Value
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData> _StringsToDraw = this._StringsToDraw

		_StringsToDraw.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.HudDrawer
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData> list = new System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData>()

		list..ctor()
		this._StringsToDraw = list
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData> list2 = new System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/StringData>()

		list2..ctor()
		this._StringsThatDidntFoundOld = list2
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/FreeText> list3 = new System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/FreeText>()

		list3..ctor()
		this._TextPool = list3
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/UsedText> list4 = new System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/UsedText>()

		list4..ctor()
		this._UsedTexts = list4
		System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/OneShotString> list5 = new System.Collections.Generic.List`1<ProjectM.StunDebug.HudDrawer/OneShotString>()

		list5..ctor()
		this._OneShotStrings = list5

		base..ctor()
		return


