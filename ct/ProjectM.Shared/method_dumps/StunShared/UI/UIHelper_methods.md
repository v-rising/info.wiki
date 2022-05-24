Type: UIHelper


	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.GameObject InstantiateGameObject(UnityEngine.GameObject prefab)

		UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(prefab) //(T original)

		UnityEngine.GameObject gameObject2 = gameObject.gameObject

		StunShared.UI.UIHelper.InitializeNewGameObject(gameObject2) //(GameObject gameObject)
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.GameObject InstantiateGameObjectUnderAnchor(UnityEngine.GameObject prefab, UnityEngine.Transform anchor)
		ulong local2 = 0

		UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(prefab, anchor, local2) //(T original, Transform parent, Boolean worldPositionStays)

		UnityEngine.GameObject gameObject2 = gameObject.gameObject

		StunShared.UI.UIHelper.InitializeNewGameObject(gameObject2) //(GameObject gameObject)
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.GameObject InstantiateGameObjectUnderAnchor(UnityEngine.GameObject prefab, UnityEngine.RectTransform anchor)
		ulong local2 = 0

		UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(prefab, anchor, local2) //(T original, Transform parent, Boolean worldPositionStays)

		UnityEngine.GameObject gameObject2 = gameObject.gameObject

		StunShared.UI.UIHelper.InitializeNewGameObject(gameObject2) //(GameObject gameObject)
		return gameObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static T InstantiatePrefab(T prefab)

		UnityEngine.GameObject gameObject = .gameObject

		StunShared.UI.UIHelper.InitializeNewGameObject(gameObject) //(GameObject gameObject)
		return Object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static T InstantiatePrefabUnderAnchor(T prefab, UnityEngine.RectTransform anchor)

		UnityEngine.GameObject gameObject = .gameObject

		StunShared.UI.UIHelper.InitializeNewGameObject(gameObject) //(GameObject gameObject)
		return Object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void InitializeNewGameObject(UnityEngine.GameObject gameObject)
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, local2) //(Object x, Object y)

		if (boolean == False)
		    System.Int64 local4 = 1

		    StunShared.UI.IInitializeableUI[] componentsInChildren = gameObject.GetComponentsInChildren<StunShared.UI.IInitializeableUI>(local4) //(Boolean includeInactive)
		    ulong local6 = 0
		    System.Int32 length = componentsInChildren.Length

		    if (local6 < length)
		        StunShared.UI.IInitializeableUI iInitializeableUI = componentsInChildren[local6]

		        if (local6 < local9)
		            local6 += local6
		            local6 += 1
		        endif
                
		          = local6.
		        local6 += 1
		        local6 += local6
		        local6 += 312
		        local6 += constant16
		          = local6.
		        local6 += 1
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SpawnEventSystemIfNotExists(UnityEngine.EventSystems.EventSystem eventSystemPrefab)

		UnityEngine.EventSystems.EventSystem eventSystem = UnityEngine.Object.FindObjectOfType<UnityEngine.EventSystems.EventSystem>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(eventSystem, local3) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.GameObject gameObject = eventSystemPrefab.gameObject

		    UnityEngine.GameObject gameObject2 = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(gameObject) //(T original)

		    UnityEngine.GameObject gameObject3 = gameObject2.gameObject

		    StunShared.UI.UIHelper.InitializeNewGameObject(gameObject3) //(GameObject gameObject)

		    UnityEngine.Object.DontDestroyOnLoad(gameObject2) //(Object target)
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.String GetLocalizedStringOrDefault(System.String keyOrText)
		ulong local1 = 0

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(keyOrText) //(String value)

		if (isNullOrWhiteSpace == False)

		    System.Boolean boolean = System.Guid.TryParse(keyOrText, local1) //(String input, Guid& result)

		    if (boolean != False)

		        ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromGuid()

		        System.String string = .ToString()

		        System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(string) //(String value)

		        if (isNullOrEmpty == False)
                    goto INSN_1827DD258
                endif
		    endif
            

		    INSN_1827DD258:
		    return keyOrText



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetTexture(UnityEngine.UI.RawImage image, UnityEngine.Texture2D texture)

		UnityEngine.GameObject gameObject = image.gameObject
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(texture, local5) //(Object x, Object y)

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != boolean)

		    gameObject.SetActive(boolean) //(Boolean value)
		endif
        

		image.texture = texture
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetParent(UnityEngine.Transform transform, UnityEngine.Transform parent, System.Boolean worldPositionStays)

		UnityEngine.Transform parent = transform.parent

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, parent) //(Object x, Object y)

		if (boolean != False)

		    transform.SetParent(parent, worldPositionStays) //(Transform parent, Boolean worldPositionStays)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetFillAmount(UnityEngine.UI.Image image, System.Single fillAmount)

		if (image != 0)

		    image.fillAmount = fillAmount
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetSprite(UnityEngine.UI.Image image, UnityEngine.Sprite sprite)

		UnityEngine.GameObject gameObject = image.gameObject
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(sprite, local5) //(Object x, Object y)

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != boolean)

		    gameObject.SetActive(boolean) //(Boolean value)
		endif
        

		image.sprite = sprite
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetColor(UnityEngine.UI.Graphic graphic, UnityEngine.Color32 color)
		System.Int32 local2 = color.rgba

		UnityEngine.Color color = .color

		UnityEngine.Color color2 = UnityEngine.Color32.op_Implicit()

		System.Boolean boolean = UnityEngine.Color.op_Inequality()

		if (boolean != False)

		    UnityEngine.Color color3 = UnityEngine.Color32.op_Implicit()

		    graphic.set_color()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetColor(TMPro.TextMeshProUGUI text, UnityEngine.Color32 color)
		System.Int32 local2 = color.rgba
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(text, local4) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Color color = .color

		    UnityEngine.Color color2 = UnityEngine.Color32.op_Implicit()

		    System.Boolean boolean2 = UnityEngine.Color.op_Inequality()

		    if (boolean2 != False)

		        UnityEngine.Color color3 = UnityEngine.Color32.op_Implicit()

		        text.set_color()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetPosition(UnityEngine.RectTransform rect, UnityEngine.Vector2 screenPosition)

		rect.set_position()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.String GetTimeString(System.Single timeLeft)
		System.Single local1 = timeLeft / 3600
		ulong local2 = 0
		System.Single local3 = local2 * 3600
		local1 = timeLeft
		System.Single local4 = local1 / 60
		ulong local5 = 0
		System.Single local6 = local5 * 60

		if ( > 0)

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("", string, ":") //(String str0, String str1, String str2)
		endif
        

		System.String string3 = System.String.Concat("", "00:") //(String str0, String str1)

		System.String string4 = .ToString()

		System.String string5 = System.String.Concat("", "0", string4, ":") //(String str0, String str1, String str2, String str3)

		System.String string6 = .ToString()

		System.String string7 = System.String.Concat("", string6, ":") //(String str0, String str1, String str2)

		System.String string8 = .ToString()

		System.String string9 = System.String.Concat(string7, "0", string8) //(String str0, String str1, String str2)
		return string9

		System.String string10 = .ToString()

		System.String string11 = System.String.Concat(string7, string10) //(String str0, String str1)
		return string11



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.Vector3 RotateVector(UnityEngine.Vector2 vector, System.Single radians)
		  =  * .
		vector. = 0
		  =  * .
		  =  * .
		  = radians * .
		vector.y = 
		vector.x = 
		return vector



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetLocalPosition(UnityEngine.RectTransform rect, UnityEngine.Vector2 position)

		rect.set_localPosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(T[] behaviours, System.Boolean isActive)
		ulong local2 = 0
		System.Int32 length = behaviours.Length

		if (local2 < length)
		    T t = behaviours[local2]

		    UnityEngine.GameObject gameObject = t.gameObject

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf != isActive)

		        UnityEngine.GameObject gameObject2 = t.gameObject

		        gameObject2.SetActive(isActive) //(Boolean value)
		    endif
            
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(System.Collections.Generic.List`1<T> behaviours, System.Boolean isActive)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		  = local2.

		[instruction error - managed method being called is null]

		if (local2 != 0)

		    UnityEngine.GameObject gameObject = local2.gameObject

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf != isActive)

		        UnityEngine.GameObject gameObject2 = local2.gameObject

		        gameObject2.SetActive(isActive) //(Boolean value)
		    endif
            
		    ulong local13 = 0
		      = local3.

		    if ( != 1)
                goto INSN_182F28EE5
            endif

		    INSN_182F28EE5:
		      = behaviours.

		    if (local13 >= behaviours)
                goto INSN_182F28F26
            endif
		      = behaviours.
		    local13 += local13
		    local13 += 1

		    INSN_182F28F26:
		      = local13.

		    if (local12 != 0)
                goto INSN_182F28F8A
            endif
		     += constant18
		    local13 += 312
		    local13 += behaviours
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182F28F8A:



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.Vector2 GetScreenPosition(UnityEngine.Camera camera, UnityEngine.Vector3 worldPosition)
		System.Single single = worldPosition.z

		UnityEngine.Vector3 vector3 = .WorldToScreenPoint()
		return vector3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.Vector2 GetScreenPosition(UnityEngine.Camera camera, UnityEngine.Vector3 worldPosition, System.Single& depth)
		System.Single single = worldPosition.z

		UnityEngine.Vector3 vector3 = .WorldToScreenPoint()
		System.Single single2 = vector3.z
		depth.m_value = single2
		return single2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(T behaviour, System.Boolean isActive)
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		      = .

		    System.Boolean activeSelf = .activeSelf

		    if (activeSelf != isActive)
		          = .

		        .SetActive(isActive) //(Boolean value)
		    endif
            
		    return
		endif
        

		UnityEngine.GameObject gameObject = behaviour.gameObject

		System.Boolean activeSelf2 = gameObject.activeSelf

		if (activeSelf2 != isActive)

		    UnityEngine.GameObject gameObject2 = behaviour.gameObject

		    gameObject2.SetActive(isActive) //(Boolean value)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.MonoBehaviour behaviour, System.Boolean isActive)

		UnityEngine.GameObject gameObject = behaviour.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != isActive)

		    UnityEngine.GameObject gameObject2 = behaviour.gameObject

		    gameObject2.SetActive(isActive) //(Boolean value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.Transform transform, UnityEngine.GameObject& cachedGO, System.Boolean isActive)

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = transform.gameObject
		    cachedGO. = gameObject
		endif
        

		System.Boolean activeSelf = .activeSelf

		if (activeSelf == isActive)
            goto INSN_1827DE081
        endif

		.SetActive(isActive) //(Boolean value)

		INSN_1827DE081:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.MonoBehaviour behaviour, UnityEngine.GameObject& cachedGO, System.Boolean isActive)

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = behaviour.gameObject
		    cachedGO. = gameObject
		endif
        

		System.Boolean activeSelf = .activeSelf

		if (activeSelf == isActive)
            goto INSN_1827DDCF1
        endif

		.SetActive(isActive) //(Boolean value)

		INSN_1827DDCF1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.GameObject[] gameObjects, System.Boolean isActive)
		ulong local2 = 0
		System.Int32 length = gameObjects.Length

		if (local2 < length)
		    UnityEngine.GameObject gameObject = gameObjects[local2]

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf != isActive)

		        gameObject.SetActive(isActive) //(Boolean value)
		    endif
            
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(System.Collections.Generic.List`1<UnityEngine.GameObject> gameObjects, System.Boolean isActive)
		ulong local3 = 0
		ulong local4 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean activeSelf = local3.activeSelf

		    if (activeSelf != isActive)

		        local3.SetActive(isActive) //(Boolean value)
		    endif
            

		    .Dispose()

		    if (local11 != 0)
                goto INSN_1827DDE40
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_1827DDE40:



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.GameObject gameObject, System.Boolean isActive)

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != isActive)

		    gameObject.SetActive(isActive) //(Boolean value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(System.Collections.Generic.List`1<UnityEngine.RectTransform> transforms, System.Boolean isActive)
		ulong local3 = 0
		ulong local4 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    UnityEngine.GameObject gameObject = local3.gameObject

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf != isActive)

		        UnityEngine.GameObject gameObject2 = local3.gameObject

		        gameObject2.SetActive(isActive) //(Boolean value)
		    endif
            

		    .Dispose()

		    if (local15 != 0)
                goto INSN_1827DDFBD
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1827DDFBD:



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.RectTransform[] transforms, System.Boolean isActive)
		ulong local2 = 0
		System.Int32 length = transforms.Length

		if (local2 < length)
		    UnityEngine.RectTransform rectTransform = transforms[local2]

		    UnityEngine.GameObject gameObject = rectTransform.gameObject

		    System.Boolean activeSelf = gameObject.activeSelf

		    if (activeSelf != isActive)

		        UnityEngine.GameObject gameObject2 = rectTransform.gameObject

		        gameObject2.SetActive(isActive) //(Boolean value)
		    endif
            
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.RectTransform transform, System.Boolean isActive)

		UnityEngine.GameObject gameObject = transform.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != isActive)

		    UnityEngine.GameObject gameObject2 = transform.gameObject

		    gameObject2.SetActive(isActive) //(Boolean value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetActive(UnityEngine.Transform transform, System.Boolean isActive)

		UnityEngine.GameObject gameObject = transform.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf != isActive)

		    UnityEngine.GameObject gameObject2 = transform.gameObject

		    gameObject2.SetActive(isActive) //(Boolean value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetComponentEnabled(UnityEngine.Behaviour component, System.Boolean isEnabled)

		System.Boolean enabled = component.enabled

		if (enabled != isEnabled)

		    component.enabled = isEnabled
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Boolean SetNativeSizedRawImage(UnityEngine.UI.RawImage rawImage, UnityEngine.Texture2D texture)
		UnityEngine.Texture m_Texture = rawImage.m_Texture

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_Texture, texture) //(Object x, Object y)

		if (boolean != False)

		    rawImage.texture = texture
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(texture, local7) //(Object x, Object y)

		    if (boolean2 != False)
		         += 1032
		        //UNKNOWN CLASS OFFSET READ HERE
		        System.Int64 local9 = 1
		        return local9
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Single ConvertTo2DPos(System.Single height)
		ulong local1 = 0

		System.Int32 height = UnityEngine.Screen.height
		System.Single local3 = height * 10
		System.Single local4 = height * 0.0009765625
		return local4



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void SetNativeSize(UnityEngine.UI.Image image)
		ulong local1 = 0
		UnityEngine.Sprite m_Sprite = image.m_Sprite

		UnityEngine.Rect rect = .rect

		[instruction error - managed method being called is null]

		System.Single pixelsPerUnit = image.pixelsPerUnit
		UnityEngine.Sprite m_Sprite2 = image.m_Sprite

		UnityEngine.Rect rect2 = .rect

		[instruction error - managed method being called is null]

		System.Single pixelsPerUnit2 = image.pixelsPerUnit

		UnityEngine.RectTransform rectTransform = image.rectTransform

		UnityEngine.RectTransform rectTransform2 = image.rectTransform

		UnityEngine.Vector2 anchorMin = rectTransform2.anchorMin

		rectTransform.anchorMax = anchorMin

		UnityEngine.RectTransform rectTransform3 = image.rectTransform

		rectTransform3.set_sizeDelta()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Boolean SetNativeSizedSprite(UnityEngine.UI.Image image, UnityEngine.Sprite sprite)
		UnityEngine.Sprite m_Sprite = image.m_Sprite

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_Sprite, sprite) //(Object x, Object y)

		if (boolean != False)

		    image.sprite = sprite
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(sprite, local7) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Sprite m_Sprite2 = image.m_Sprite
		        ulong local10 = 0

		        UnityEngine.Rect rect = .rect

		        [instruction error - managed method being called is null]

		        System.Single pixelsPerUnit = image.pixelsPerUnit
		        UnityEngine.Sprite m_Sprite3 = image.m_Sprite

		        UnityEngine.Rect rect2 = .rect

		        [instruction error - managed method being called is null]

		        System.Single pixelsPerUnit2 = image.pixelsPerUnit

		        UnityEngine.RectTransform rectTransform = image.rectTransform

		        UnityEngine.RectTransform rectTransform2 = image.rectTransform

		        UnityEngine.Vector2 anchorMin = rectTransform2.anchorMin

		        rectTransform.anchorMax = anchorMin

		        UnityEngine.RectTransform rectTransform3 = image.rectTransform

		        rectTransform3.set_sizeDelta()
		        return True
		    endif
            
		    ulong local35 = 0
		    return local35
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Boolean SetNativeSizedSprite(UnityEngine.UI.Image image, UnityEngine.Sprite sprite, UnityEngine.Vector2 localPosition)
		ulong local3 = 0
		UnityEngine.Sprite m_Sprite = image.m_Sprite

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_Sprite, sprite) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        

		UnityEngine.RectTransform rectTransform = image.rectTransform
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(sprite, local10) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1827DE7C3
        endif

		UnityEngine.Rect rect = .rect

		System.Single xMax = .xMax

		[instruction error - managed method being called is null]

		System.Single yMax = .yMax

		[instruction error - managed method being called is null]

		INSN_1827DE7C3:

		UnityEngine.Vector2 offsetMin = rectTransform.offsetMin

		rectTransform.offsetMin = localPosition

		UnityEngine.Vector2 offsetMax = rectTransform.offsetMax

		rectTransform.offsetMax = localPosition
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void CopyRectData(UnityEngine.RectTransform to, UnityEngine.RectTransform from)

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = localPosition.z

		to.set_localPosition()

		UnityEngine.Vector2 anchoredPosition = from.anchoredPosition

		to.anchoredPosition = anchoredPosition

		UnityEngine.Vector2 anchorMax = from.anchorMax

		to.anchorMax = anchorMax

		UnityEngine.Vector2 anchorMin = from.anchorMin

		to.anchorMin = anchorMin

		UnityEngine.Vector2 sizeDelta = from.sizeDelta

		to.sizeDelta = sizeDelta
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Byte[] HexToByteArray(System.String hexString)
		System.Int32 m_stringLength = hexString.m_stringLength
		m_stringLength -= il2cppMethodInfo
		System.Byte[] local2 = new System.Byte[m_stringLength]
		ulong local3 = 0

		if (local3 < hexString.m_stringLength)
		    System.Int32 2 = 2

		    System.String string = hexString.Substring(local3, 2) //(Int32 startIndex, Int32 length)
		    System.Int32 16 = 16

		    System.Byte byte = System.Convert.ToByte(string, 16) //(String value, Int32 fromBase)
		    local3 -= 16
		    local3 += 2
		    local3. = byte
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.String ByteArrayToHex(System.Byte[] bytes)
		System.Int32 length = bytes.Length
		length += length
		System.Char[] local2 = new System.Char[length]
		ulong local3 = 0
		System.Int32 48 = 48
		System.Int32 length2 = bytes.Length

		if (local3 < length2)
		    System.Byte local5 = bytes[local3]
		    System.Int32 0 = 0
		     += local5
		    local2[0] = 48
		    System.Int32 1 = 1
		    local3 += 1
		     += local5
		    local2[0] = 48
		    local3 += 2
		endif
        
		ulong local9 = 0

		System.String string = local9.CreateString(local2) //(Char[] val)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.Vector2 GetImageSize(UnityEngine.UI.Image image)
		ulong local1 = 0

		UnityEngine.RectTransform rectTransform = image.rectTransform

		UnityEngine.Rect rect = .rect

		[instruction error - managed method being called is null]

		UnityEngine.RectTransform rectTransform2 = image.rectTransform

		UnityEngine.Rect rect2 = .rect

		[instruction error - managed method being called is null]
		return rect2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static UnityEngine.Vector2 GetImageSize(UnityEngine.UI.RawImage image)
		ulong local1 = 0

		UnityEngine.RectTransform rectTransform = image.rectTransform

		UnityEngine.Rect rect = .rect

		[instruction error - managed method being called is null]

		UnityEngine.RectTransform rectTransform2 = image.rectTransform

		UnityEngine.Rect rect2 = .rect

		[instruction error - managed method being called is null]
		return rect2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.Void CaptureScreenshot(System.Nullable`1<System.Int32> sizeMultiplier)

		if (constant11 == 0)
		endif
        
		ulong local1 = 0

		System.String string = System.String.Format("{0}_{1:000000}.{2}", "VRising_Screenshot", local3, "png") //(String format, Object arg0, Object arg1, Object arg2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean == False)
            goto INSN_1827DCF35
        endif
		 += 1
		return

		INSN_1827DCF35:

		if (string == 0)
            goto INSN_1827DCFCF
        endif

		if ( == local1)
            goto INSN_1827DCF58
        endif

		System.Int32 value = .Value

		INSN_1827DCF58:
		System.Int32 2 = 2

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ScreenshotSizeMultiplier", 2) //(String key, Int32 defaultValue)

		UnityEngine.ScreenCapture.CaptureScreenshot(string, int) //(String filename, Int32 superSize)

		System.String string2 = System.String.Format("Saved screenshot(x{0}): {1}", int, string) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string2) //(Object message)

		INSN_1827DCFCF:
		return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.String GetScreenshotFileName(System.String baseName, System.String extName)

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		System.String string = System.String.Format("{0}_{1:000000}.{2}", baseName, local4, extName) //(String format, Object arg0, Object arg1, Object arg2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean == False)
            goto INSN_1827DD3CE
        endif
		 += 1

		INSN_1827DD3CE:
		return string



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	static System.String ToRoman(System.Int32 number)

		if (number <= 0xF9F)

		    if (number < 1000)

		        if (number < 900)

		            if (number < 500)

		                if (number < 400)

		                    if (number < 100)

		                        if (number < 90)

		                            if (number < 50)

		                                if (number < 40)

		                                    if (number < 10)

		                                        if (number < 9)

		                                            if (number < 5)

		                                                if (number < 4)
		                                                    System.Int32 local2 = number - 1

		                                                    System.String string = StunShared.UI.UIHelper.ToRoman(local2) //(Int32 number)

		                                                    System.String string2 = System.String.Concat("I", string) //(String str0, String str1)
		                                                    return string2
		                                                endif
                                                        

		                                                System.String string3 = StunShared.UI.UIHelper.ToRoman()

		                                                System.String string4 = System.String.Concat("IV", string3) //(String str0, String str1)
		                                                return string4
		                                            endif
                                                    

		                                            System.String string5 = StunShared.UI.UIHelper.ToRoman()

		                                            System.String string6 = System.String.Concat("V", string5) //(String str0, String str1)
		                                            return string6
		                                        endif
                                                

		                                        System.String string7 = StunShared.UI.UIHelper.ToRoman()

		                                        System.String string8 = System.String.Concat("IX", string7) //(String str0, String str1)
		                                        return string8
		                                    endif
                                            

		                                    System.String string9 = StunShared.UI.UIHelper.ToRoman()

		                                    System.String string10 = System.String.Concat("X", string9) //(String str0, String str1)
		                                    return string10
		                                endif
                                        

		                                System.String string11 = StunShared.UI.UIHelper.ToRoman()

		                                System.String string12 = System.String.Concat("XL", string11) //(String str0, String str1)
		                                return string12
		                            endif
                                    

		                            System.String string13 = StunShared.UI.UIHelper.ToRoman()

		                            System.String string14 = System.String.Concat("L", string13) //(String str0, String str1)
		                            return string14
		                        endif
                                

		                        System.String string15 = StunShared.UI.UIHelper.ToRoman()

		                        System.String string16 = System.String.Concat("XC", string15) //(String str0, String str1)
		                        return string16
		                    endif
                            

		                    System.String string17 = StunShared.UI.UIHelper.ToRoman()

		                    System.String string18 = System.String.Concat("C", string17) //(String str0, String str1)
		                    return string18
		                endif
                        

		                System.String string19 = StunShared.UI.UIHelper.ToRoman()

		                System.String string20 = System.String.Concat("CD", string19) //(String str0, String str1)
		                return string20
		            endif
                    

		            System.String string21 = StunShared.UI.UIHelper.ToRoman()

		            System.String string22 = System.String.Concat("D", string21) //(String str0, String str1)
		            return string22
		        endif
                

		        System.String string23 = StunShared.UI.UIHelper.ToRoman()

		        System.String string24 = System.String.Concat("CM", string23) //(String str0, String str1)
		        return string24
		    endif
            

		    System.String string25 = StunShared.UI.UIHelper.ToRoman()

		    System.String string26 = System.String.Concat("M", string25) //(String str0, String str1)
		    return string26
		    System.String empty = System.String.Empty
		    return empty
		endif
        
		System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		argumentOutOfRangeException..ctor("insert value betwheen 1 and 3999") //(String paramName)



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UIHelper
	System.Void .ctor()

		base..ctor()
		return


