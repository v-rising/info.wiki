Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView/<>c
	static System.Void .cctor()
		ProjectM.UI.StartGameLoadMenuView/<>c enumeratorInstance = new ProjectM.UI.StartGameLoadMenuView/<>c()

		enumeratorInstance..ctor()
		ProjectM.UI.StartGameLoadMenuView/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView/<>c
	System.Void <Awake>b__53_2()

		UnityEngine.Application.OpenURL("https://cdn.stunlock.com/legal/Privacy_Policy_VRising.pdf") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView/<>c
	System.Void <Awake>b__53_3()

		UnityEngine.Application.OpenURL("https://cdn.stunlock.com/legal/Terms_of_Service_VRising.pdf") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuView/<>c
	System.Void <Start>b__57_0(System.String id)

		System.Boolean boolean = System.String.Equals(id, "PersonalDataLink") //(String a, String b)

		if (boolean != False)

		    UnityEngine.Application.OpenURL("https://www.stunlock.com/userdata") //(String url)
		endif
        

		System.Boolean boolean2 = System.String.Equals(id, "UnityAnalyticsLink") //(String a, String b)

		if (boolean2 == False)
            goto INSN_180667996
        endif

		UnityEngine.Application.OpenURL("https://unity3d.com/legal/privacy-policy") //(String url)
		return

		INSN_180667996:
		return


