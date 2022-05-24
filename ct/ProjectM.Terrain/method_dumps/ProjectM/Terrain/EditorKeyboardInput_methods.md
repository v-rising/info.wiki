Type: EditorKeyboardInput


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.EditorKeyboardInput
	System.Boolean WasPressedThisFrame(UnityEngine.KeyCode keyCode)
		System.Int32 local2 = keyCode.value__

		ProjectM.Terrain.EditorKeyboardInput.AssertKeyCode()
		System.Boolean local4 =  != 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.EditorKeyboardInput
	System.Boolean WasReleasedThisFrame(UnityEngine.KeyCode keyCode)
		System.Int32 local2 = keyCode.value__

		ProjectM.Terrain.EditorKeyboardInput.AssertKeyCode()
		System.Boolean local4 =  != 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.EditorKeyboardInput
	System.Boolean IsPressed(UnityEngine.KeyCode keyCode)
		System.Int32 local2 = keyCode.value__

		ProjectM.Terrain.EditorKeyboardInput.AssertKeyCode()
		System.Boolean local4 = constant2 != 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.EditorKeyboardInput
	static System.Void AssertKeyCode(UnityEngine.KeyCode keyCode)

		if (keyCode < 510)
		    return
		endif
        
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor(string) //(String message)


