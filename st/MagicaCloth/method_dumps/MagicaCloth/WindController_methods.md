Type: WindController


	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	System.Void OnDirectionY(System.Single value)
		this.angleY = value

		UnityEngine.Transform transform = base.transform

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		transform.set_rotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	System.Void OnDirectionX(System.Single value)
		this.angleX = value

		UnityEngine.Transform transform = base.transform

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		transform.set_rotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	System.Void OnMain(System.Single value)

		MagicaCloth.MagicaDirectionalWind component = base.GetComponent<MagicaCloth.MagicaDirectionalWind>()

		component.Main = value
		UnityEngine.Renderer arrowRenderer = this.arrowRenderer

		System.Boolean boolean = UnityEngine.Object.op_Implicit(arrowRenderer) //(Object exists)

		if (boolean != False)
		    ulong local8 = 0

		    System.Single single = UnityEngine.Mathf.InverseLerp(local8, 50, value) //(Single a, Single b, Single value)
		    UnityEngine.Gradient arrowGradient = this.arrowGradient
		    value = single

		    UnityEngine.Color color = .Evaluate(50) //(Single time)
		    UnityEngine.Renderer arrowRenderer2 = this.arrowRenderer

		    UnityEngine.Material material = arrowRenderer2.GetMaterial()

		    material.set_color()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	System.Void OnTurbulence(System.Single value)

		MagicaCloth.MagicaDirectionalWind component = base.GetComponent<MagicaCloth.MagicaDirectionalWind>()

		component.Turbulence = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	MagicaCloth.MagicaDirectionalWind get_Wind()

		MagicaCloth.MagicaDirectionalWind component = base.GetComponent<MagicaCloth.MagicaDirectionalWind>()
		return component



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	System.Void UpdateDirection()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		transform.set_rotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.WindController
	System.Void .ctor()
		UnityEngine.Gradient gradient = new UnityEngine.Gradient()

		gradient..ctor()
		this.arrowGradient = gradient
		this.angleY = 180

		base..ctor()
		return


