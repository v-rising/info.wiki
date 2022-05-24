Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StartConversionWorldLoggingSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.StartConversionWorldLoggingSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(UnityEngine.Transform transform)

		UnityEngine.GameObject gameObject = transform.gameObject

		UnityEngine.SceneManagement.Scene scene = gameObject.scene

		System.String name = .name

		[instruction error - managed method being called is null]

		if (name == 0)

		    if (constant9 == 0)

		        UnityEngine.GameObject gameObject2 = transform.gameObject

		        UnityEngine.SceneManagement.Scene scene2 = gameObject2.scene

		        System.String name2 = .name

		        System.String string = System.String.Concat("Converting Scene ", name2) //(String str0, String str1)

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()


