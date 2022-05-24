Type: AutoRotate


	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoRotate
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoRotate
	System.Void Update()
		ulong local2 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		System.Single interval = this.interval
		this.time = deltaTime

		UnityEngine.Transform transform = base.transform
		System.Single local7 = deltaTime * 3.1415927
		System.Single single = this.rotateAngle.z

		transform.set_eulerAngles()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoRotate
	System.Void OnMoveButton()

		System.Boolean enabled = base.enabled
		System.Boolean local3 = enabled == False

		base.enabled = local3
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoRotate
	System.Void .ctor()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.rotateAngle.z = single
		this.interval = 2

		base..ctor()
		return


