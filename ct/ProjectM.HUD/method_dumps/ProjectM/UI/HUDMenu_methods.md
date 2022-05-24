Type: HUDMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	Unity.Entities.Entity CreateEntity(Unity.Entities.EntityManager entityManager)
		ulong local2 = 0

		Unity.Entities.Entity entity = .CreateEntity()

		.AddComponentObject(entity, this) //(Entity entity, Object componentData)

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> dynamicBuffer = .AddBuffer<Unity.Entities.LinkedEntityGroup>()

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(dynamicBuffer) //(T elem)

		this.OnAddToEntity()
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void OnAddToEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void _ResetInAnimation()
		StunShared.UI.Motion2DInOut openMotions = this.OpenMotions
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(openMotions, local3) //(Object x, Object y)

		if (boolean != False)
		    StunShared.UI.Motion2DInOut openMotions2 = this.OpenMotions
		    ulong local7 = 0

		    StunShared.UI.Evaluateable/State state = openMotions2.Evaluate(local7) //(Boolean show)
		endif
        
		StunShared.UI.Motion2DInOut openMotions3 = this.OpenMotions
		ulong local11 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(openMotions3, local11) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182B91C3A
        endif
		StunShared.UI.Motion2DInOut openMotions4 = this.OpenMotions
		ulong local15 = 0
		System.Int32 1 = 1

		openMotions4.Evaluate(1, local15) //(Direction direction, Single t)

		INSN_182B91C3A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void _OnEnabled()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void _OnDisabled()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void OnEnable()

		this._ResetInAnimation()
		ProjectM.UISoundMapping soundMapping = this.SoundMapping
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(soundMapping, local3) //(Object x, Object y)

		if (boolean == False)
		    Stunlock.Fmod.FmodEvent openSoundOld = this.OpenSoundOld

		    ProjectM.Audio.UIAudio.Play(openSoundOld) //(FmodEvent fmodEvent)
		else
		    ProjectM.UISoundType openSound = this.OpenSound
		    ProjectM.UISoundMapping soundMapping2 = this.SoundMapping

		    ProjectM.Audio.UIAudio.Play(soundMapping2, openSound) //(UISoundMapping soundMapping, UISoundType soundType)
		endif
        
		System.Action onEnabled = this.OnEnabled

		if (onEnabled == 0)
            goto INSN_182B919E5
        endif

		onEnabled.Invoke()

		INSN_182B919E5:

		MagicaCloth.Define/Error error = base.VerifyData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void OnDisable()
		ProjectM.UISoundMapping soundMapping = this.SoundMapping
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(soundMapping, local3) //(Object x, Object y)

		if (boolean == False)
		    Stunlock.Fmod.FmodEvent closeSoundOld = this.CloseSoundOld

		    ProjectM.Audio.UIAudio.Play(closeSoundOld) //(FmodEvent fmodEvent)
		else
		    ProjectM.UISoundType closeSound = this.CloseSound
		    ProjectM.UISoundMapping soundMapping2 = this.SoundMapping

		    ProjectM.Audio.UIAudio.Play(soundMapping2, closeSound) //(UISoundMapping soundMapping, UISoundType soundType)
		endif
        
		System.Action onDisabled = this.OnDisabled

		if (onDisabled == 0)
            goto INSN_182B91922
        endif

		onDisabled.Invoke()

		INSN_182B91922:

		MagicaCloth.Define/Error error = base.VerifyData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void Update()
		StunShared.UI.Motion2DInOut openMotions = this.OpenMotions
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(openMotions, local3) //(Object x, Object y)

		if (boolean != False)
		    StunShared.UI.Motion2DInOut openMotions2 = this.OpenMotions

		    StunShared.UI.Evaluateable/State state = openMotions2.Evaluate(True) //(Boolean show)
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.UI.LayoutGroup[] componentsInChildren = gameObject.GetComponentsInChildren<UnityEngine.UI.LayoutGroup>()
		ulong local11 = 0
		System.Int32 length = componentsInChildren.Length

		if (local11 >= length)
            goto INSN_182B91B55
        endif
		UnityEngine.UI.LayoutGroup layoutGroup = componentsInChildren[local11]

		System.Boolean enabled = layoutGroup.enabled

		if (enabled == False)
            goto INSN_182B91B4F
        endif

		UnityEngine.Transform transform = layoutGroup.transform

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()

		UnityEngine.UI.LayoutRebuilder.MarkLayoutForRebuild(component) //(RectTransform rect)

		INSN_182B91B4F:
		local11 += 1

		INSN_182B91B55:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenu
	System.Void .ctor()

		base..ctor()
		return


