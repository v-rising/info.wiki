Type: <>c


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController/<>c
	static System.Void .cctor()
		MagicaCloth.ModelController/<>c enumeratorInstance = new MagicaCloth.ModelController/<>c()

		enumeratorInstance..ctor()
		MagicaCloth.ModelController/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController/<>c
	System.Void <OnNextButton>b__7_0(UnityEngine.Animator ani)

		ani.SetTrigger("Next") //(String name)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController/<>c
	System.Void <OnBackButton>b__8_0(UnityEngine.Animator ani)

		ani.SetTrigger("Back") //(String name)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController/<>c
	System.Void <OnActiveButton>b__10_0(MagicaCloth.BaseCloth cloth)

		UnityEngine.GameObject gameObject = cloth.gameObject

		UnityEngine.GameObject gameObject2 = cloth.gameObject

		System.Boolean activeSelf = gameObject2.activeSelf
		System.Boolean local8 = activeSelf == False

		gameObject.SetActive(local8) //(Boolean value)
		return
		throw new System.NullReferenceException()


