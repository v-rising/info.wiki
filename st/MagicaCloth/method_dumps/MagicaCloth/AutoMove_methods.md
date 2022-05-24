Type: AutoMove


	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoMove
	System.Void Start()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 localPosition = .localPosition
		System.Single single = localPosition.z
		this.startPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoMove
	System.Void Update()
		ulong local2 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		System.Single interval = this.interval
		this.time = deltaTime
		System.Single local5 = deltaTime * 3.1415927
		deltaTime = local5
		System.Single single = this.direction.z
		deltaTime = local5
		local5 = deltaTime
		  = local5 * .

		UnityEngine.Transform transform = base.transform
		System.Single single2 = this.startPosition.z

		transform.set_localPosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoMove
	System.Void OnMoveButton()

		System.Boolean enabled = base.enabled
		System.Boolean local3 = enabled == False

		base.enabled = local3
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.AutoMove
	System.Void .ctor()

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z
		this.direction.z = single
		this.length = 0.5
		this.interval = 2

		base..ctor()
		return


