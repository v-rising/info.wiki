Type: UIPartsItem


	Generated Pseudocode:

	Declaring Type: MagicaCloth.UIPartsItem
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UIPartsItem
	System.Void Init(System.String title, System.Int32 id, System.Action`2<System.Int32,System.Int32> onClick)
		MagicaCloth.UIPartsItem/<>c__DisplayClass5_0 enumeratorInstance = new MagicaCloth.UIPartsItem/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		enumeratorInstance.onClick = onClick
		enumeratorInstance.<>4__this = this
		UnityEngine.UI.Text text = this.text

		text.text = title
		UnityEngine.UI.Button prefButton = this.prefButton
		this.id = id
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = prefButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(enumeratorInstance, {'<Init>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		UnityEngine.UI.Button nextButton = this.nextButton
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = nextButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(enumeratorInstance, {'<Init>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.UIPartsItem
	System.Void .ctor()

		base..ctor()
		return


