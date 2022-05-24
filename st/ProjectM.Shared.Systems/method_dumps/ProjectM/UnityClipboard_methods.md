Type: UnityClipboard


	Generated Pseudocode:

	Declaring Type: ProjectM.UnityClipboard
	static System.Void SetText(System.String text)
		UnityEngine.TextEditor textEditor = new UnityEngine.TextEditor()

		textEditor..ctor()

		textEditor.text = text

		textEditor.SelectAll()

		textEditor.Copy()

		if (constant7 != 0)
		else
		    ulong local7 = 0
		endif
        

		System.String string = System.String.Concat("Exception while copying to clipboard: ", local7) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityClipboard
	static System.Boolean TryGetText(System.String& text)
		UnityEngine.TextEditor textEditor = new UnityEngine.TextEditor()

		textEditor..ctor()

		System.Boolean boolean = textEditor.CanPaste()

		if (boolean != False)

		    System.Boolean boolean2 = textEditor.Paste()

		    if (boolean2 != False)

		        System.String text = textEditor.text
		        text. = text
		    else

		        if (constant10 != 0)
		        else
		            ulong local12 = 0
		        endif
                

		        System.String string = System.String.Concat("Exception while pasting from clipboard: ", local12) //(String str0, String str1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		        ulong local17 = 0
		    endif
            
		    return local17
		    throw new System.NullReferenceException()


