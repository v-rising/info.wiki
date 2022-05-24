Type: OffsetPropAnimation


	Generated Pseudocode:

	Declaring Type: OffsetPropAnimation
	System.Void Start()

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		ulong local3 = 0

		System.Single single = UnityEngine.Random.Range(local3, 1) //(Single minInclusive, Single maxInclusive)

		component.SetFloat("Offset", single) //(String name, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: OffsetPropAnimation
	System.Void .ctor()

		base..ctor()
		return


