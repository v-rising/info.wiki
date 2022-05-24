Type: SliderStart


	Generated Pseudocode:

	Declaring Type: MagicaCloth.SliderStart
	System.Void Start()

		UnityEngine.UI.Slider component = base.GetComponent<UnityEngine.UI.Slider>()

		System.Boolean boolean = UnityEngine.Object.op_Implicit(component) //(Object exists)

		if (boolean != False)
		    UnityEngine.UI.Slider/SliderEvent m_OnValueChanged = component.m_OnValueChanged
		    UnityEngine.Events.UnityAction`1<System.Single> unityAction = new UnityEngine.Events.UnityAction`1<System.Single>()

		    unityAction..ctor(this, {'OnChangeValue' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnValueChanged.AddListener(unityAction) //(UnityAction`1 call)

		    System.Single value = component.value

		    component.value = 0.0010000000474974513

		    component.value = value
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SliderStart
	System.Void OnChangeValue(System.Single value)
		UnityEngine.UI.Text text = this.text

		System.Boolean boolean = UnityEngine.Object.op_Implicit(text) //(Object exists)

		if (boolean != False)
		    UnityEngine.UI.Text text2 = this.text
		    System.String lable = this.lable

		    System.String string = System.String.Format("{0} ({1:0.0})", lable, boolean) //(String format, Object arg0, Object arg1)

		    text2.text = string
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.SliderStart
	System.Void .ctor()
		this.lable = ""

		base..ctor()
		return


