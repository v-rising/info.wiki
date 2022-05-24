Type: Motion2DNGUIBinding


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	StunShared.UI.Motion2DTimelineBinding[] get_OriginalBindings()
		StunShared.UI.Motion2DTimelineBinding[] OriginalBindings = this.<OriginalBindings>k__BackingField
		return OriginalBindings



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	System.Void set_OriginalBindings(StunShared.UI.Motion2DTimelineBinding[] value)
		this.<OriginalBindings>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	System.Void Awake()
		StunShared.UI.Motion2DBindingData data = this.Data
		StunShared.UI.Motion2DTimelineBinding[] bindings = data.Bindings
		System.Int32 length = bindings.Length
		StunShared.UI.Motion2DTimelineBinding[] local4 = new StunShared.UI.Motion2DTimelineBinding[length]
		this.<OriginalBindings>k__BackingField = local4
		StunShared.UI.Motion2DBindingData data2 = this.Data
		StunShared.UI.Motion2DTimelineBinding[] bindings2 = data2.Bindings
		StunShared.UI.Motion2DTimelineBinding[] OriginalBindings = this.<OriginalBindings>k__BackingField
		ulong local9 = 0

		bindings2.CopyTo(OriginalBindings, local9) //(Array array, Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static StunShared.UI.Motion2DValues GetMotion2DValues(UnityEngine.GameObject go)

		UnityEngine.RectTransform component = il2cppMethodInfo.GetComponent<UnityEngine.RectTransform>()

		UnityEngine.Vector2 anchoredPosition = component.anchoredPosition

		UnityEngine.UI.Graphic component2 = il2cppMethodInfo.GetComponent<UnityEngine.UI.Graphic>()
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component2, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Color white = UnityEngine.Color.white
		else

		    UnityEngine.Color color = component2.color

		    UnityEngine.Color color2 = component2.color
		endif
        

		UnityEngine.UI.Image component3 = il2cppMethodInfo.GetComponent<UnityEngine.UI.Image>()
		ulong local16 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component3, local16) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1835CF545
        endif

		INSN_1835CF545:

		UnityEngine.CanvasGroup component4 = il2cppMethodInfo.GetComponent<UnityEngine.CanvasGroup>()
		ulong local21 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(component4, local21) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1835CF5B4
        endif

		System.Single alpha = component4.alpha

		INSN_1835CF5B4:

		UnityEngine.UI.LayoutElement component5 = il2cppMethodInfo.GetComponent<UnityEngine.UI.LayoutElement>()
		ulong local27 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component5, local27) //(Object x, Object y)

		if (boolean4 != False)
            goto INSN_1835CF616
        endif
		ulong local29 = 0

		UnityEngine.Vector2 zero = UnityEngine.Vector2.zero

		INSN_1835CF616:

		System.Single preferredWidth = component5.preferredWidth

		System.Single preferredHeight = component5.preferredHeight

		UnityEngine.Quaternion localRotation = component5.localRotation

		UnityEngine.Vector3 eulerAngles = component5.eulerAngles

		UnityEngine.Vector3 localScale = component5.localScale
		go. = preferredWidth
		go.m_CachedPtr = preferredWidth
		go. = 
		go. = localScale
		return go
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static StunShared.UI.Motion2DMask GetDifference(StunShared.UI.Motion2DValues values1, StunShared.UI.Motion2DValues values2, StunShared.UI.Motion2DMask mask)
		System.Int32 local3 = mask.value__

		if (mask != 1)

		    if (mask != 1)
		    else

		        if (local3 != 2)
		              = values1.

		            if (local3 != 2)
		            else

		                if (local3 != 4)

		                    if (local3 != 4)
		                    else

		                        if (local3 != 8)

		                            System.Boolean boolean = UnityEngine.Color.op_Inequality()

		                            if (boolean != False)
		                            else

		                                if (local3 != 64)

		                                    if (local3 != 64)
		                                    else

		                                        if (local3 != 16)

		                                            if (local3 != 16)
		                                            else

		                                                if (local3 != 32)

		                                                    if (local3 != 32)
		                                                    else

		                                                        if (local3 != 0)
		                                                        else

		                                                            if (local3 < 0)

		                                                                if (local3 != 0)
		                                                                else

		                                                                    if (local3 < 0)

		                                                                        if (local3 != 0)
		                                                                        else
		                                                                            ulong local41 = 0
		                                                                        endif
                                                                                
		                                                                        return local41



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static UnityEngine.Color GetColor(UnityEngine.Color color, System.Single alpha)
		color.r = alpha
		return color



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static System.Void GetGraphicComponents(UnityEngine.GameObject go, UnityEngine.CanvasGroup& canvasGroup, TMPro.TextMeshProUGUI& textMeshPro, UnityEngine.UI.Text& text)
		System.Collections.Generic.List`1<UnityEngine.UI.Graphic> list = new System.Collections.Generic.List`1<UnityEngine.UI.Graphic>()

		list..ctor()
		list. = list

		go.GetComponents<UnityEngine.UI.Graphic>()

		UnityEngine.CanvasGroup component = go.GetComponent<UnityEngine.CanvasGroup>()
		canvasGroup. = component

		TMPro.TextMeshProUGUI component2 = go.GetComponent<TMPro.TextMeshProUGUI>()
		textMeshPro. = component2

		UnityEngine.UI.Text component3 = go.GetComponent<UnityEngine.UI.Text>()
		text. = component3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static System.Void SetMotion2DValues(StunShared.UI.Motion2DValues& values, UnityEngine.GameObject go, StunShared.UI.Motion2DMask mask, StunShared.UI.Motion2DComponentData componentData)
		. = 18446744073709551614
		System.Int32 local4 = mask.value__
		ulong local5 = 0
		ulong local6 = 0
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(go, local8) //(Object x, Object y)

		if (boolean == False)
		    System.Boolean hasComponent = componentData.RectTransform.HasComponent
		    StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image = componentData.Image
		    StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement = componentData.LayoutElement
		    System.Boolean hasComponent2 = componentData.RectTransform.HasComponent
		    StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image2 = componentData.Image
		    StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement2 = componentData.LayoutElement

		    if (boolean != False)

		        if ( == local6)

		            UnityEngine.Vector3 localPosition = .localPosition
		            System.Single single = localPosition.z

		            if (local4 != 0)
		            endif
                    

		            if (local4 == 0)
                        goto INSN_1835CF9D2
                    endif
		              = values.

		            INSN_1835CF9D2:

		            UnityEngine.Vector3 localPosition2 = .localPosition
		            System.Single single2 = localPosition2.z

		            System.Boolean boolean2 = UnityEngine.Vector3.op_Inequality()

		            if (boolean2 == False)
                        goto INSN_1835CFA3C
                    endif

		            local13.set_localPosition()

		            INSN_1835CFA3C:
		        endif
                

		        if (boolean2 == False)
                    goto INSN_1835D04CE
                endif
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image3 = componentData.Image
		        StunShared.UI.Motion2DComponent`1<UnityEngine.CanvasGroup> canvasGroup = componentData.CanvasGroup
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement3 = componentData.LayoutElement
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image4 = componentData.Image
		        StunShared.UI.Motion2DComponent`1<TMPro.TextMeshProUGUI> textMeshPro = componentData.TextMeshPro
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement4 = componentData.LayoutElement
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Text> text = componentData.Text
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement5 = componentData.LayoutElement

		        if (local4 == 0)
                    goto INSN_1835D007C
                endif
		        UnityEngine.Color color = values.Color
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image5 = componentData.Image
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement6 = componentData.LayoutElement

		        if (constant27 == 0)
                    goto INSN_1835CFEA5
                endif
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image6 = componentData.Image
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement7 = componentData.LayoutElement
		        System.Int64 local43 = 32
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image7 = componentData.Image
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement8 = componentData.LayoutElement
		        ulong local47 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        [instruction error - managed method being called is null]
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Boolean boolean3 = UnityEngine.Color.op_Inequality()

		        if (boolean3 != False)

		            [instruction error - managed method being called is null]
		        endif
                
		        local6 += 1
		        local43 += 8
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image8 = componentData.Image
		        StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement9 = componentData.LayoutElement
		    endwhile
            
		    goto INSN_1835CFD21
            

		    UnityEngine.Vector2 anchoredPosition = .anchoredPosition

		    if (local43 == 0)
                goto INSN_1835CFCBC
            endif

		    INSN_1835CFCBC:

		    if (local43 == 0)
                goto INSN_1835CFCC6
            endif
		      = values.

		    INSN_1835CFCC6:
		    ulong local61 = 0

		    UnityEngine.Vector2 anchoredPosition2 = .anchoredPosition

		    .anchoredPosition = local61

		    INSN_1835CFD21:
		    ulong local64 = 0

		    [instruction error - managed method being called is null]

		    if (anchoredPosition2 == 0)
                goto INSN_1835CFE9B
            endif
		    ulong local65 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying != False)
                goto INSN_1835CFE9B
            endif
		    StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image9 = componentData.Image
		    StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement10 = componentData.LayoutElement

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1835CFDDB
            endif

		    [instruction error - managed method being called is null]

		    INSN_1835CFDDB:
		    local6 += 1
		    ulong local74 = 0
		    System.Int32 32 = 32

		    .Dispose()

		    if (local6 != 0)
                goto INSN_1835D0860
            endif

		    if (local6 == 0)
                goto INSN_1835CFEC5
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1835CFE9B:

		    INSN_1835CFEA5:

		    INSN_1835CFEC5:

		    if ( == 0)
                goto INSN_1835CFEF9
            endif

		    System.Single alpha = canvasGroup.alpha

		    if (canvasGroup == 0)
                goto INSN_1835CFEF9
            endif

		    canvasGroup.set_alpha()

		    INSN_1835CFEF9:

		    if ( == 0)
                goto INSN_1835CFFB8
            endif

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean5 = UnityEngine.Color.op_Inequality()

		    if (boolean5 == False)
                goto INSN_1835CFFB8
            endif

		    [instruction error - managed method being called is null]

		    INSN_1835CFFB8:

		    if ( == 0)
                goto INSN_1835D0094
            endif

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean6 = UnityEngine.Color.op_Inequality()

		    if (boolean6 == False)
                goto INSN_1835D0094
            endif

		    [instruction error - managed method being called is null]

		    INSN_1835D007C:
		    System.Int64 local95 = 32

		    INSN_1835D0094:

		    if ( <= 0)
                goto INSN_1835D04CE
            endif

		    if (constant98 == 0)
                goto INSN_1835D0350
            endif
		    ulong local103 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (constant76 != 0)

		        [instruction error - managed method being called is null]
		        //UNKNOWN CLASS OFFSET READ HERE

		        [instruction error - managed method being called is null]
		    endif
            
		    local74 += 1
		    local95 += 8
		endwhile
        
		ulong local108 = 0

		[instruction error - managed method being called is null]

		if (constant98 == 0)
            goto INSN_1835D0348
        endif
		ulong local109 = 0

		System.Boolean isPlaying2 = UnityEngine.Application.isPlaying

		if (isPlaying2 != False)
            goto INSN_1835D0348
        endif

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_1835D02EC
        endif

		[instruction error - managed method being called is null]

		INSN_1835D02EC:

		.Dispose()

		if (local6 != 0)
            goto INSN_1835D089B
        endif

		INSN_1835D0348:

		INSN_1835D0350:

		if ( == 0)
            goto INSN_1835D037F
        endif

		System.Single alpha2 = canvasGroup.alpha

		if (canvasGroup == 0)
            goto INSN_1835D037F
        endif

		canvasGroup.set_alpha()

		INSN_1835D037F:

		if ( == 0)
            goto INSN_1835D0425
        endif

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE

		if (anchoredPosition2 == 0)
            goto INSN_1835D0425
        endif

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		INSN_1835D0425:

		if ( == 0)
            goto INSN_1835D04CE
        endif

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE

		if (text == 0)
            goto INSN_1835D04CE
        endif

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		INSN_1835D04CE:

		if ( <= 0)
            goto INSN_1835D052A
        endif

		if (constant143 == 0)
            goto INSN_1835D052A
        endif
		  = .

		if (local96 == 0)
            goto INSN_1835D052A
        endif

		local96.set_fillAmount()

		INSN_1835D052A:

		if ( <= 0)
            goto INSN_1835D064C
        endif

		UnityEngine.Quaternion localRotation = .localRotation

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single3 = eulerAngles.z

		UnityEngine.Quaternion localRotation2 = .localRotation

		UnityEngine.Vector3 eulerAngles2 = .eulerAngles
		System.Single single4 = eulerAngles2.z

		if (local13 == 0)
            goto INSN_1835D064C
        endif

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		local13.set_localRotation()

		INSN_1835D064C:

		if (local13 == 0)
            goto INSN_1835D0751
        endif

		UnityEngine.Vector3 localScale = .localScale
		System.Single single5 = localScale.z

		if ( <= 0)
            goto INSN_1835D06C5
        endif

		INSN_1835D06C5:

		if ( <= 0)
            goto INSN_1835D06DD
        endif

		INSN_1835D06DD:

		UnityEngine.Vector3 localScale2 = .localScale
		System.Single single6 = localScale2.z

		System.Boolean boolean8 = UnityEngine.Vector3.op_Inequality()

		if (boolean8 == False)
            goto INSN_1835D0751
        endif

		local13.set_localScale()

		INSN_1835D0751:

		if (boolean8 == False)
            goto INSN_1835D080B
        endif

		if (constant172 == 0)
            goto INSN_1835D080B
        endif

		if ( <= 0)
            goto INSN_1835D07CA
        endif

		[instruction error - managed method being called is null]

		if (single5 == 0)
            goto INSN_1835D07CA
        endif

		[instruction error - managed method being called is null]

		INSN_1835D07CA:

		if ( <= 0)
            goto INSN_1835D080B
        endif

		[instruction error - managed method being called is null]

		if (single5 == 0)
            goto INSN_1835D080B
        endif

		[instruction error - managed method being called is null]
		endif
    
		return
		throw new System.NullReferenceException()

		INSN_1835D0860:

		INSN_1835D089B:



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static System.Void SetMotion2DValues(StunShared.UI.Motion2DValues& values, UnityEngine.GameObject go, StunShared.UI.Motion2DMask mask)
		. = 18446744073709551614
		System.Int32 local3 = mask.value__
		ulong local4 = 0
		ulong local5 = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(go, local7) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Transform transform = .transform

		    UnityEngine.RectTransform component = .GetComponent<UnityEngine.RectTransform>()

		    if (constant17 != 0)
		        ulong local13 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component, local13) //(Object x, Object y)

		        if (boolean2 != False)
                    goto INSN_1835D0EFC
                endif

		        UnityEngine.Vector3 localPosition = .localPosition
		        System.Single single = localPosition.z

		        if (local3 != 0)
		        endif
                

		        if (local3 == 0)
                    goto INSN_1835D0BD0
                endif
		          = values.

		        INSN_1835D0BD0:

		        UnityEngine.Vector3 localPosition2 = .localPosition
		        System.Single single2 = localPosition2.z

		        System.Boolean boolean3 = UnityEngine.Vector3.op_Inequality()

		        if (boolean3 == False)
                    goto INSN_1835D0C3E
                endif

		        transform.localPosition = local4
		    endif
            

		    if (boolean3 == False)
                goto INSN_1835D186B
            endif
		    System.Collections.Generic.List`1<UnityEngine.UI.Graphic> list = new System.Collections.Generic.List`1<UnityEngine.UI.Graphic>()

		    list..ctor()
		    list. = list

		    .GetComponents<UnityEngine.UI.Graphic>()

		    UnityEngine.CanvasGroup component2 = .GetComponent<UnityEngine.CanvasGroup>()

		    TMPro.TextMeshProUGUI component3 = .GetComponent<TMPro.TextMeshProUGUI>()

		    UnityEngine.UI.Text component4 = .GetComponent<UnityEngine.UI.Text>()

		    if ( <= local5)
                goto INSN_1835D13A9
            endif
		    UnityEngine.Color color = values.Color

		    if (constant60 == 0)
                goto INSN_1835D114F
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean4 = .MoveNext()

		    if (boolean4 == False)
                goto INSN_1835D0F90
            endif

		    System.Object object = .System.IConvertible.ToType()

		    System.Boolean boolean5 = UnityEngine.Color.op_Inequality()

		    if (boolean5 == False)
                goto INSN_1835D0E20
            endif

		    System.Int32 int32 = local4.CompareTo()

		    INSN_1835D0EFC:

		    UnityEngine.Vector2 anchoredPosition = local4.anchoredPosition

		    if (local3 == 0)
                goto INSN_1835D0F2A
            endif

		    INSN_1835D0F2A:

		    if (constant60 == 0)
                goto INSN_1835D0F35
            endif
		      = values.

		    INSN_1835D0F35:
		    ulong local46 = 0

		    UnityEngine.Vector2 anchoredPosition2 = local4.anchoredPosition

		    local4.anchoredPosition = local46

		    INSN_1835D0F90:
		    local5 += 1

		    .Dispose()

		    if (color != 0)
                goto INSN_1835D1C1A
            endif

		    if (local5 == 0)
                goto INSN_1835D101F
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1835D101F:
		    ulong local51 = 0

		    [instruction error - managed method being called is null]

		    if (-1 == 0)
                goto INSN_1835D1169
            endif
		    ulong local52 = 0

		    System.Boolean isPlaying = UnityEngine.Application.isPlaying

		    if (isPlaying != False)
                goto INSN_1835D1169
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean6 = .MoveNext()

		    if (boolean6 == False)
                goto INSN_1835D10BB
            endif

		    [instruction error - managed method being called is null]

		    INSN_1835D10BB:
		    local50 += 1

		    .Dispose()

		    if (color != 0)
                goto INSN_1835D1C2B
            endif

		    if (local50 == 0)
                goto INSN_1835D1169
            endif
		    System.Int32 local58 = local50 - 1

		    INSN_1835D114F:

		    INSN_1835D1169:
		    ulong local60 = 0

		    System.Boolean boolean7 = UnityEngine.Object.op_Inequality(component2, local60) //(Object x, Object y)

		    if (boolean7 == False)
                goto INSN_1835D11DB
            endif

		    System.Single alpha = component2.alpha

		    if (component2 == 0)
                goto INSN_1835D11DB
            endif

		    component2.set_alpha()

		    INSN_1835D11DB:
		    ulong local66 = 0

		    System.Boolean boolean8 = UnityEngine.Object.op_Inequality(component3, local66) //(Object x, Object y)

		    if (boolean8 == False)
                goto INSN_1835D12C2
            endif

		    UnityEngine.Color color2 = .color

		    System.Boolean boolean9 = UnityEngine.Color.op_Inequality()

		    if (boolean9 == False)
                goto INSN_1835D12C2
            endif

		    component3.color = color

		    INSN_1835D12C2:
		    ulong local79 = 0

		    System.Boolean boolean10 = UnityEngine.Object.op_Inequality(component4, local79) //(Object x, Object y)

		    if (boolean10 == False)
                goto INSN_1835D13A9
            endif

		    UnityEngine.Color color3 = .color

		    System.Boolean boolean11 = UnityEngine.Color.op_Inequality()

		    if (boolean11 == False)
                goto INSN_1835D13A9
            endif

		    component4.color = color

		    INSN_1835D13A9:

		    if ( <= 0)
                goto INSN_1835D186B
            endif

		    if (anchoredPosition2 == 0)
                goto INSN_1835D1621
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean12 = .MoveNext()

		    if (boolean12 == False)
                goto INSN_1835D14C1
            endif

		    System.Object object2 = .System.IConvertible.ToType()
		      = object2.

		    if (local4 == 0)
                goto INSN_1835D1400
            endif

		    System.Object object3 = .System.IConvertible.ToType()

		    System.Int32 int322 = local4.CompareTo()

		    INSN_1835D14C1:
		    int322 = local58
		    local58 += 1

		    .Dispose()

		    if (color != 0)
                goto INSN_1835D1C66
            endif

		    if (local58 == 0)
                goto INSN_1835D153B
            endif
		    System.Int32 local98 = local58 - 1
		    int322 = local98
		    if ( == 682) local58 = local98

		    INSN_1835D153B:
		    ulong local99 = 0

		    [instruction error - managed method being called is null]

		    if (int322 == 0)
                goto INSN_1835D1621
            endif
		    ulong local100 = 0

		    System.Boolean isPlaying2 = UnityEngine.Application.isPlaying

		    if (isPlaying2 != False)
                goto INSN_1835D1621
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean13 = .MoveNext()

		    if (boolean13 == False)
                goto INSN_1835D15DB
            endif

		    [instruction error - managed method being called is null]

		    INSN_1835D15DB:

		    .Dispose()

		    if (color != 0)
                goto INSN_1835D1C77
            endif

		    INSN_1835D1621:
		    ulong local107 = 0

		    System.Boolean boolean14 = UnityEngine.Object.op_Inequality(component2, local107) //(Object x, Object y)

		    if (boolean14 == False)
                goto INSN_1835D1693
            endif

		    System.Single alpha2 = component2.alpha

		    if (component2 == 0)
                goto INSN_1835D1693
            endif

		    component2.set_alpha()

		    INSN_1835D1693:
		    ulong local113 = 0

		    System.Boolean boolean15 = UnityEngine.Object.op_Inequality(component3, local113) //(Object x, Object y)

		    if (boolean15 == False)
                goto INSN_1835D177F
            endif

		    UnityEngine.Color color4 = .color

		    if (component3 == 0)
                goto INSN_1835D177F
            endif

		    UnityEngine.Color color5 = .color

		    component3.color = color

		    INSN_1835D177F:
		    ulong local119 = 0

		    System.Boolean boolean16 = UnityEngine.Object.op_Inequality(component4, local119) //(Object x, Object y)

		    if (boolean16 == False)
                goto INSN_1835D186B
            endif

		    UnityEngine.Color color6 = .color

		    if (component4 == 0)
                goto INSN_1835D186B
            endif

		    UnityEngine.Color color7 = .color

		    component4.color = color

		    INSN_1835D186B:

		    if ( <= 0)
                goto INSN_1835D18F0
            endif

		    UnityEngine.UI.Image component5 = .GetComponent<UnityEngine.UI.Image>()
		    ulong local126 = 0

		    System.Boolean boolean17 = UnityEngine.Object.op_Inequality(component5, local126) //(Object x, Object y)

		    if (boolean17 == False)
                goto INSN_1835D18F0
            endif

		    if (component5 == 0)
                goto INSN_1835D18F0
            endif

		    component5.set_fillAmount()

		    INSN_1835D18F0:

		    if ( <= 0)
                goto INSN_1835D19E1
            endif

		    UnityEngine.Quaternion localRotation = .localRotation

		    UnityEngine.Vector3 eulerAngles = .eulerAngles
		    System.Single single3 = eulerAngles.z

		    UnityEngine.Quaternion localRotation2 = .localRotation

		    if (transform == 0)
                goto INSN_1835D19E1
            endif

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		    transform.set_localRotation()

		    INSN_1835D19E1:

		    if (transform == 0)
                goto INSN_1835D1AE8
            endif

		    UnityEngine.Vector3 localScale = .localScale
		    System.Single single4 = localScale.z

		    if ( <= 0)
                goto INSN_1835D1A5B
            endif

		    INSN_1835D1A5B:

		    if ( <= 0)
                goto INSN_1835D1A74
            endif

		    INSN_1835D1A74:

		    UnityEngine.Vector3 localScale2 = .localScale
		    System.Single single5 = localScale2.z

		    System.Boolean boolean18 = UnityEngine.Vector3.op_Inequality()

		    if (boolean18 == False)
                goto INSN_1835D1AE8
            endif

		    transform.set_localScale()

		    INSN_1835D1AE8:

		    if (boolean18 == False)
                goto INSN_1835D1BD1
            endif

		    UnityEngine.UI.LayoutElement component6 = .GetComponent<UnityEngine.UI.LayoutElement>()
		    ulong local158 = 0

		    System.Boolean boolean19 = UnityEngine.Object.op_Inequality(component6, local158) //(Object x, Object y)

		    if (boolean19 == False)
                goto INSN_1835D1BD1
            endif

		    if ( <= 0)
                goto INSN_1835D1B8B
            endif

		    System.Single preferredWidth = component6.preferredWidth

		    if (component6 == 0)
                goto INSN_1835D1B8B
            endif

		    component6.set_preferredWidth()

		    INSN_1835D1B8B:

		    if ( <= 0)
                goto INSN_1835D1BD1
            endif

		    System.Single preferredHeight = component6.preferredHeight

		    if (component6 == 0)
                goto INSN_1835D1BD1
            endif

		    component6.set_preferredHeight()
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1835D1C1A:
		throw new System.NullReferenceException()

		INSN_1835D1C2B:

		INSN_1835D1C66:
		throw new System.NullReferenceException()

		INSN_1835D1C77:



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	System.Void Evaluate(System.Single t, System.Boolean invokeEventCallbacks)
		StunShared.UI.Motion2DBindingData data = this.Data
		ulong local4 = 0

		if (data.ComponentData == local4)
		    UnityEngine.GameObject[] gameObjects = data.GameObjects
		    System.Int32 length = gameObjects.Length
		    StunShared.UI.Motion2DComponentData[] local7 = new StunShared.UI.Motion2DComponentData[length]
		    data.ComponentData = local7
		    StunShared.UI.Motion2DBindingData data2 = this.Data
		    StunShared.UI.Motion2DComponentData[] componentData = data2.ComponentData

		    if (local4 < componentData.Length)
		        UnityEngine.GameObject[] gameObjects2 = data2.GameObjects
		        UnityEngine.GameObject gameObject = gameObjects2[local4]
		        ulong local13 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(gameObject, local13) //(Object x, Object y)

		        if (boolean != False)
		            StunShared.UI.Motion2DBindingData data3 = this.Data
		            StunShared.UI.Motion2DComponentData[] componentData2 = data3.ComponentData

		            StunShared.UI.Motion2DComponentData componentData3 = StunShared.UI.Motion2DNGUIBinding.GetComponentData()
		            System.Int64 local20 = local4 * 112
		            local20 += 32
		            local20 += componentData2
		            local20.m_value = constant26
		            System.Boolean hasComponent = componentData3.RectTransform.HasComponent
		            local20. = hasComponent
		            StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Image> image = componentData3.Image
		            local20. = image
		            StunShared.UI.Motion2DComponent`1<UnityEngine.CanvasGroup> canvasGroup = componentData3.CanvasGroup
		            local20. = canvasGroup
		            StunShared.UI.Motion2DComponent`1<TMPro.TextMeshProUGUI> textMeshPro = componentData3.TextMeshPro
		            local20. = textMeshPro
		            StunShared.UI.Motion2DComponent`1<UnityEngine.UI.Text> text = componentData3.Text
		            local20. = text
		            StunShared.UI.Motion2DComponent`1<UnityEngine.UI.LayoutElement> layoutElement = componentData3.LayoutElement
		            local20. = layoutElement
		        endif
                
		        StunShared.UI.Motion2DBindingData data4 = this.Data
		        local4 += 1
		    endif
            

		    if (invokeEventCallbacks == False)
                goto INSN_1835CE616
            endif
		    System.Collections.Generic.List`1<StunShared.UI.Motion2DEvent> events = this.Events

		    if (local4 < )
		        ulong local29 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = events._items
		        T t = _items[local4]

		        if (constant32 != 0)

		            .Invoke(null) //(T obj)
		        endif
                
		        System.Collections.Generic.List`1<StunShared.UI.Motion2DEvent> events2 = this.Events
		        local4 += 1
		        local4 += 24

		        if (events2 == 0)
		        endwhile
                
		        goto INSN_1835CE616
                
		    else
		        StunShared.UI.Motion2DBindingData data5 = this.Data
		        this._PrevTime = t

		        StunShared.UI.Motion2DNGUIBinding.Evaluate(t, data5) //(Single t, Motion2DBindingData data)
		        return
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static StunShared.UI.Motion2DComponentData GetComponentData(UnityEngine.GameObject go)
		System.Int32 112 = 112

		UnityEngine.Transform transform = il2cppMethodInfo.transform

		StunShared.UI.Motion2DComponent`1<T> motion2DComponent = StunShared.UI.Motion2DComponent`1.Create()
		System.Collections.Generic.List`1<UnityEngine.UI.Graphic> list = new System.Collections.Generic.List`1<UnityEngine.UI.Graphic>()

		list..ctor()

		il2cppMethodInfo.GetComponents<UnityEngine.UI.Graphic>(list) //(List`1 results)

		StunShared.UI.Motion2DComponent`1<T> motion2DComponent2 = StunShared.UI.Motion2DComponent`1.Create()

		StunShared.UI.Motion2DComponent`1<T> motion2DComponent3 = StunShared.UI.Motion2DComponent`1.Create()

		StunShared.UI.Motion2DComponent`1<T> motion2DComponent4 = StunShared.UI.Motion2DComponent`1.Create()

		StunShared.UI.Motion2DComponent`1<T> motion2DComponent5 = StunShared.UI.Motion2DComponent`1.Create()

		StunShared.UI.Motion2DComponent`1<T> motion2DComponent6 = StunShared.UI.Motion2DComponent`1.Create()
		go. = constant29
		go.m_CachedPtr = 
		go. = constant29
		go. = 
		go. = constant29
		go. = 
		go. = constant29
		return go
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	StunShared.UI.Evaluateable/State EvaluateTime(System.Single elapsed, System.Boolean invokeEventCallbacks)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("Motion2DNGUIBinding does not support EvaluateTime. Are you intending to use Motion2DBinding?") //(String message)



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	static System.Void Evaluate(System.Single t, StunShared.UI.Motion2DBindingData data)
		ulong local2 = 0
		StunShared.UI.Motion2DTimeline timeline = data.Timeline
		StunShared.UI.Motion2DTimelineBinding[] bindings = data.Bindings

		timeline.Evaluate(bindings, t) //(Motion2DTimelineBinding[] bindings, Single t)
		System.Int64 local6 = 32
		ulong local7 = 0

		if (local2 < Motion2DTimeline)
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    if (local7 < t)
		    endif
            
		    StunShared.UI.Motion2DComponentData[] componentData = data.ComponentData

		    if (componentData == 0)
                goto INSN_1835CE90F
            endif
		    System.Int32 length = componentData.Length

		    if (Motion2DTimeline >= length)
                goto INSN_1835CE90F
            endif
		    StunShared.UI.Motion2DTimelineBinding[] bindings2 = data.Bindings
		    System.Int32 length2 = bindings2.Length
		    UnityEngine.GameObject[] gameObjects = data.GameObjects
		    UnityEngine.GameObject gameObject = gameObjects[]
		    System.Int64 local15 = Motion2DTimeline * 112
		    System.Int64 local16 = Motion2DTimeline * 168
		    StunShared.UI.Motion2DComponentData local17 = componentData[local15]
		    StunShared.UI.Motion2DComponentData local18 = componentData[local15]
		    StunShared.UI.Motion2DComponentData local19 = componentData[local15]
		    StunShared.UI.Motion2DComponentData local20 = componentData[local15]
		    StunShared.UI.Motion2DComponentData local21 = componentData[local15]
		    StunShared.UI.Motion2DTimelineBinding local22 = bindings2[local16]
		    StunShared.UI.Motion2DComponentData local23 = componentData[local15]
		    StunShared.UI.Motion2DComponentData local24 = componentData[local15]
		    System.Int64 local25 = Motion2DTimeline * 168
		    ulong local26 = 0
		     += local25

		    StunShared.UI.Motion2DNGUIBinding.SetMotion2DValues()

		    INSN_1835CE90F:
		    StunShared.UI.Motion2DTimelineBinding[] bindings3 = data.Bindings
		    System.Int32 length3 = bindings3.Length
		    UnityEngine.GameObject[] gameObjects2 = data.GameObjects
		    UnityEngine.GameObject gameObject2 = gameObjects2[local25]
		    System.Int64 local31 = local25 * 168
		    System.Int64 local32 = local25 * 168
		    StunShared.UI.Motion2DTimelineBinding local33 = bindings3[local31]
		     += local32

		    StunShared.UI.Motion2DNGUIBinding.SetMotion2DValues()
		    local2 += 1
		    local6 += 16
		endif
        

		if (local2 >= Motion2DTimeline)
            goto INSN_1835CEC0B
        endif
		ulong local35 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		if (t <= local7)
            goto INSN_1835CEBF5
        endif

		if (1 <= t)
            goto INSN_1835CEBF5
        endif
		StunShared.UI.Motion2DComponentData[] componentData2 = data.ComponentData

		if (componentData2 == 0)
            goto INSN_1835CEB50
        endif
		System.Int32 length4 = componentData2.Length

		if (Motion2DTimeline >= length4)
            goto INSN_1835CEB50
        endif
		StunShared.UI.Motion2DTimelineBinding[] bindings4 = data.Bindings
		System.Int32 length5 = bindings4.Length
		UnityEngine.GameObject[] gameObjects3 = data.GameObjects
		UnityEngine.GameObject gameObject3 = gameObjects3[]
		System.Int64 local42 = Motion2DTimeline * 112
		System.Int64 local43 = Motion2DTimeline * 168
		StunShared.UI.Motion2DComponentData local44 = componentData2[local42]
		StunShared.UI.Motion2DComponentData local45 = componentData2[local42]
		StunShared.UI.Motion2DComponentData local46 = componentData2[local42]
		StunShared.UI.Motion2DComponentData local47 = componentData2[local42]
		StunShared.UI.Motion2DComponentData local48 = componentData2[local42]
		StunShared.UI.Motion2DTimelineBinding local49 = bindings4[local43]
		StunShared.UI.Motion2DComponentData local50 = componentData2[local42]
		StunShared.UI.Motion2DComponentData local51 = componentData2[local42]
		System.Int64 local52 = Motion2DTimeline * 168
		 += local52

		StunShared.UI.Motion2DNGUIBinding.SetMotion2DValues()

		INSN_1835CEB50:
		StunShared.UI.Motion2DTimelineBinding[] bindings5 = data.Bindings
		System.Int32 length6 = bindings5.Length
		UnityEngine.GameObject[] gameObjects4 = data.GameObjects
		UnityEngine.GameObject gameObject4 = gameObjects4[local52]
		System.Int64 local57 = local52 * 168
		System.Int64 local58 = local52 * 168
		StunShared.UI.Motion2DTimelineBinding local59 = bindings5[local57]
		 += local58

		StunShared.UI.Motion2DNGUIBinding.SetMotion2DValues()

		INSN_1835CEBF5:
		local2 += 1
		local6 += 16

		if (local58 != constant43)
            goto INSN_1835CE9E1
        endif

		INSN_1835CEC0B:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DNGUIBinding
	System.Void .ctor()
		System.Collections.Generic.List`1<StunShared.UI.Motion2DEvent> list = new System.Collections.Generic.List`1<StunShared.UI.Motion2DEvent>()

		list..ctor()
		this.Events = list
		this._PrevTime = -1

		base..ctor()
		return


