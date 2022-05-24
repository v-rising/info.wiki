Type: DemoGUIMessage


	Generated Pseudocode:

	Declaring Type: RootMotion.DemoGUIMessage
	System.Void OnGUI()
		UnityEngine.Color color = this.color

		UnityEngine.GUI.color = color
		System.String text = this.text

		UnityEngine.GUILayoutOption[] gUILayoutOptionArray = System.Array.Empty<UnityEngine.GUILayoutOption>()

		UnityEngine.GUILayout.Label(text, gUILayoutOptionArray) //(String text, GUILayoutOption[] options)

		UnityEngine.Color white = UnityEngine.Color.white

		UnityEngine.GUI.set_color()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.DemoGUIMessage
	System.Void .ctor()

		UnityEngine.Color white = UnityEngine.Color.white
		this.color = constant2

		base..ctor()
		return


