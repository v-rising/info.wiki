Type: NewsPanelEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.String get_CacheDir()
		ulong local1 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ImageCache") //(String path1, String path2)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void Awake()
		ProjectM.UI.SimpleStunButton imageButton = this.ImageButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = imageButton.m_OnClick

		m_OnClick.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton imageButton2 = this.ImageButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = imageButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'ReadMoreButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton readMoreButton = this.ReadMoreButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = readMoreButton.m_OnClick

		m_OnClick3.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton readMoreButton2 = this.ReadMoreButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = readMoreButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'ReadMoreButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton prevButton = this.PrevButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = prevButton.m_OnClick

		m_OnClick5.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton prevButton2 = this.PrevButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = prevButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'PrevButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick6.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SimpleStunButton nextButton = this.NextButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = nextButton.m_OnClick

		m_OnClick7.RemoveAllListeners()
		ProjectM.UI.SimpleStunButton nextButton2 = this.NextButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick8 = nextButton2.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'NextButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick8.AddListener(unityAction4) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void PrevButton_OnClick()
		System.Action _OnPrev = this._OnPrev

		if (_OnPrev != 0)

		    _OnPrev.Invoke()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void NextButton_OnClick()
		System.Action _OnNext = this._OnNext

		if (_OnNext != 0)

		    _OnNext.Invoke()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void OnEnable()
		ProjectM.UI.SimpleStunButton imageButton = this.ImageButton

		imageButton.InitInstantHighlight()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void OnDestroy()
		UnityEngine.Texture2D _Texture = this._Texture
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Texture, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Texture2D _Texture2 = this._Texture

		    UnityEngine.Object.Destroy(_Texture2) //(Object obj)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void ReadMoreButton_OnClick()
		ProjectM.UI.NewsPanelEntryData _Data = this._Data

		if (_Data != 0)
		    System.String linkURL = _Data.LinkURL

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(linkURL) //(String value)

		    if (isNullOrEmpty == False)

		        System.Boolean boolean = linkURL.StartsWith("https://") //(String value)

		        if (boolean != False)
		            ProjectM.UI.NewsPanelEntryData _Data2 = this._Data
		            System.String linkURL2 = _Data2.LinkURL

		            UnityEngine.Application.OpenURL(linkURL2) //(String url)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Boolean IsValidLink(System.String link)

		[instruction error - managed method being called is null]

		if ("https://" != 0)
		    ulong local3 = 0
		    return local3
		endif
        

		System.Boolean boolean = link.StartsWith("https://") //(String value)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void SetData(ProjectM.UI.NewsPanelEntryData data, System.Boolean display, System.Boolean displayProgress, System.Single progress, System.Action`1<System.Boolean> onProgressChange, System.Action onPrev, System.Action onNext)
		this._Data = data
		this._Progress = 0
		this._OnProgressChange = 0
		this._DisplayProgress = displayProgress
		this._OnPrev = 0
		this._OnNext = 0

		this.DoUpdate(display) //(Boolean display)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void DoUpdate(System.Boolean display)

		this.UpdateDownloader()

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, display) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.RawImage image = this.Image

		UnityEngine.GameObject gameObject2 = image.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton readMoreButton = this.ReadMoreButton

		UnityEngine.GameObject gameObject3 = readMoreButton.gameObject
		ProjectM.UI.NewsPanelEntryData _Data = this._Data

		if (_Data != 0)
		    System.String linkURL = _Data.LinkURL

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(linkURL) //(String value)

		    if (isNullOrEmpty == False)

		        System.Boolean boolean = linkURL.StartsWith("https://") //(String value)

		        if (boolean != False)
		            ProjectM.UI.NewsPanelEntryData _Data2 = this._Data
		            System.String linkText = _Data2.LinkText

		            System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(linkText) //(String value)
		            System.Boolean local24 = isNullOrEmpty2 == False
		        else
		            ulong local25 = 0
		        endif
                

		        StunShared.UI.UIHelper.SetActive(gameObject3, local25) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.UI.Image progressBar = this.ProgressBar

		        UnityEngine.GameObject gameObject4 = progressBar.gameObject
		        System.Boolean _DisplayProgress = this._DisplayProgress

		        StunShared.UI.UIHelper.SetActive(gameObject4, _DisplayProgress) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.UI.Image progressBar2 = this.ProgressBar
		        System.Single _Progress = this._Progress

		        progressBar2.fillAmount = _Progress
		        ProjectM.UI.SimpleStunButton prevButton = this.PrevButton

		        UnityEngine.GameObject gameObject5 = prevButton.gameObject

		        if (this._Hover != False)
                    goto INSN_181E0C357
                endif

		        INSN_181E0C357:
		        System.Boolean _DisplayProgress2 = this._DisplayProgress
		        System.Boolean local40 = _DisplayProgress2 != False

		        StunShared.UI.UIHelper.SetActive(gameObject5, local40) //(GameObject gameObject, Boolean isActive)
		        ProjectM.UI.SimpleStunButton nextButton = this.NextButton

		        UnityEngine.GameObject gameObject6 = nextButton.gameObject

		        if (this._Hover != False)
                    goto INSN_181E0C38F
                endif

		        INSN_181E0C38F:
		        System.Boolean _DisplayProgress3 = this._DisplayProgress
		        System.Boolean local47 = _DisplayProgress3 != False

		        StunShared.UI.UIHelper.SetActive(gameObject6, local47) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.UI.RawImage image2 = this.Image
		        UnityEngine.Texture2D _Texture = this._Texture
		        ulong local52 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_Texture, local52) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_181E0C3E9
                endif

		        INSN_181E0C3E9:
		        ulong local55 = 0

		        image2.texture = local55
		        UnityEngine.UI.RawImage image3 = this.Image
		        UnityEngine.Texture2D _Texture2 = this._Texture
		        ulong local60 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_Texture2, local60) //(Object x, Object y)
		        ulong local62 = 0

		        if (boolean3 == False)
                    goto INSN_181E0C44D
                endif

		        UnityEngine.Color white = UnityEngine.Color.white

		        INSN_181E0C44D:
		        ulong local65 = 0

		        [instruction error - managed method being called is null]

		        image3.color = local65
		        ProjectM.UI.NewsPanelEntryData _Data3 = this._Data
		        TMPro.TMP_Text titleText = this.TitleText
		        System.String title = _Data3.Title

		        titleText.text = title
		        ProjectM.UI.NewsPanelEntryData _Data4 = this._Data
		        TMPro.TMP_Text bodyText = this.BodyText
		        System.String text = _Data4.Text

		        bodyText.text = text
		        ProjectM.UI.NewsPanelEntryData _Data5 = this._Data
		        TMPro.TMP_Text linkText2 = this.LinkText
		        System.String linkText3 = _Data5.LinkText

		        linkText2.text = linkText3
		        ProjectM.UI.SimpleStunButton readMoreButton2 = this.ReadMoreButton

		        if (readMoreButton2.IsHovered == False)
                    goto INSN_181E0C5C1
                endif
		        StunLocalization.LocalizationKey lK_OpenLinkInBrowser = this.LK_OpenLinkInBrowser

		        UnityEngine.Transform transform = readMoreButton2.transform

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z
		        System.Int32 5 = 5

		        ProjectM.UI.TooltipManagerComponent.SetTooltip()

		        INSN_181E0C5C1:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void ShowTooltipIfHovered(ProjectM.UI.SimpleStunButton button, StunLocalization.LocalizationKey key)

		if (button.IsHovered != False)

		    UnityEngine.Transform transform = button.transform

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z
		    System.Int32 5 = 5

		    ProjectM.UI.TooltipManagerComponent.SetTooltip()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void UpdateDownloader()

		if (constant1 == 0)
		endif
        
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
            goto INSN_181E0CEBB
        endif
		ProjectM.UI.NewsPanelEntryData _Data = this._Data
		System.String _ImageUrlHash = _Data._ImageUrlHash
		System.String _DownloadedImageUrlHash = this._DownloadedImageUrlHash

		System.Boolean boolean2 = System.String.op_Inequality(_DownloadedImageUrlHash, _ImageUrlHash) //(String a, String b)

		if (boolean2 == False)
            goto INSN_181E0CF54
        endif

		INSN_181E0CEBB:

		if (_DownloadedImageUrlHash != 0)
            goto INSN_181E0CFA6
        endif
		ProjectM.UI.NewsPanelEntryData _Data2 = this._Data
		System.String imageURL = _Data2.ImageURL

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(imageURL) //(String value)

		if (isNullOrWhiteSpace != False)
            goto INSN_181E0CF54
        endif
		ProjectM.UI.NewsPanelEntryData _Data3 = this._Data
		System.String _ImageUrlHash2 = _Data3._ImageUrlHash

		System.Boolean boolean3 = this.TryLoadTextureFromDisk(_ImageUrlHash2, local2) //(String imageUrlHash, Texture2D& tex)

		if (boolean3 != False)
            goto INSN_181E0CF62
        endif
		ProjectM.UI.NewsPanelEntryData _Data4 = this._Data
		System.String imageURL2 = _Data4.ImageURL

		UnityEngine.Networking.UnityWebRequest texture = UnityEngine.Networking.UnityWebRequestTexture.GetTexture(imageURL2) //(String uri)
		this._WebRequest = texture

		UnityEngine.Networking.UnityWebRequestAsyncOperation unityWebRequestAsyncOperation = .SendWebRequest()

		INSN_181E0CF54:
		return

		INSN_181E0CF62:
		this._Texture = local2
		  = local2.
		this._Texture = local2
		return

		INSN_181E0CFA6:

		UnityEngine.Networking.UnityWebRequest/Result result = .result

		if (result == 0)
            goto INSN_181E0D109
        endif

		UnityEngine.Networking.UnityWebRequest/Result result2 = .result

		if (result2 != 1)
            goto INSN_181E0D0F1
        endif

		[instruction error - managed method being called is null]

		if (result2 == 0)
            goto INSN_181E0D15D
        endif

		[instruction error - managed method being called is null]
		this._Texture = result2
		ulong local31 = 0

		.name = "NewsPanelEntry"
		this._Texture = "NewsPanelEntry"
		  = local31.

		.TrySaveTextureToDisk()
		local34 += 1

		.ClearWebRequest()

		if (local2 != 0)
            goto INSN_181E0D170
        endif

		if (local34 == 0)
            goto INSN_181E0D0F1
        endif
		System.UInt32 local37 = local34 - 1

		if ( == 292)
            goto INSN_181E0CF54
        endif

		INSN_181E0D0F1:

		.ClearWebRequest()
		return

		INSN_181E0D109:

		System.Single downloadProgress = .downloadProgress
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void TrySaveTextureToDisk(UnityEngine.Texture2D texture, System.String imageUrlHash)
		ulong local4 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ImageCache") //(String path1, String path2)

		System.Boolean boolean = System.IO.Directory.Exists(string) //(String path)

		if (boolean == False)

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(string) //(String path)
		endif
        

		System.String string2 = System.IO.Path.Combine(string, imageUrlHash) //(String path1, String path2)

		System.String string3 = System.String.Concat(string2, ".png") //(String str0, String str1)

		System.Byte[] byteArray = UnityEngine.ImageConversion.EncodeToPNG(texture) //(Texture2D tex)

		System.IO.File.WriteAllBytes(string3, byteArray) //(String path, Byte[] bytes)

		UnityEngine.Debug.LogError("Unable to Save Texture to disk!") //(Object message)

		UnityEngine.Debug.LogException()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Boolean TryLoadTextureFromDisk(System.String imageUrlHash, UnityEngine.Texture2D& tex)
		ulong local5 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ImageCache") //(String path1, String path2)

		System.String string2 = System.String.Concat(imageUrlHash, ".png") //(String str0, String str1)

		System.String string3 = System.IO.Path.Combine(string, string2) //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string3) //(String path)

		if (boolean != False)
		    System.IO.FileInfo fileInfo = new System.IO.FileInfo()

		    fileInfo..ctor(string3) //(String fileName)

		    System.Int64 length = fileInfo.Length

		    System.Byte[] byteArray = System.IO.File.ReadAllBytes(string3) //(String path)
		    UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		    texture2D..ctor(1, 1) //(Int32 width, Int32 height)

		    texture2D.name = "NewsPanelEntry"

		    System.Boolean boolean2 = UnityEngine.ImageConversion.LoadImage(texture2D, byteArray) //(Texture2D tex, Byte[] data)
		    tex. = texture2D
		else

		    UnityEngine.Debug.LogWarning("Error loading News Texture from disk!") //(Object message)

		    UnityEngine.Debug.LogException()
		    ulong local30 = 0
		endif
        
		return local30
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void ClearWebRequest()

		if (this != 0)

		    this.Abort()

		    this.Dispose()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	static System.String ComputeSha256Hash(System.String rawString)
		ulong local2 = 0
		ulong local3 = 0

		System.Security.Cryptography.SHA256 sHA256 = System.Security.Cryptography.SHA256.Create()
		ulong local5 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		System.Byte[] bytes = uTF8.GetBytes(rawString) //(String s)

		System.Byte[] byteArray = sHA256.ComputeHash(bytes) //(Byte[] buffer)
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		if (local2 < byteArray.Length)
		    local2 += 32
		    local2 += byteArray

		    System.String string = local2.ToString("x2") //(String format)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string) //(String value)
		    local2 += 1
		endwhile
        
		goto INSN_181E0C1A7
        

		System.String string2 = stringBuilder.ToString()

		if (sHA256 == 0)
            goto INSN_181E0C171
        endif

		INSN_181E0C171:

		if (local17 != 0)
            goto INSN_181E0C1B7
        endif
		return string2
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E0C1A7:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E0C1B7:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void OnPointerEnter(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<System.Boolean> _OnProgressChange = this._OnProgressChange
		this._Hover = True

		if (_OnProgressChange != 0)
		    ulong local3 = 0

		    _OnProgressChange.Invoke(local3) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void OnPointerExit(UnityEngine.EventSystems.PointerEventData eventData)
		System.Action`1<System.Boolean> _OnProgressChange = this._OnProgressChange
		this._Hover = False

		if (_OnProgressChange != 0)

		    _OnProgressChange.Invoke(True) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void OnDisable()
		this._Hover = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanelEntry
	System.Void .ctor()

		base..ctor()
		return


