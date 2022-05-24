Type: MemoizedColor


	Generated Pseudocode:

	Declaring Type: StunShared.UI.MemoizedColor
	System.String GetString(UnityEngine.Color val)

		System.Boolean boolean = UnityEngine.Color.op_Inequality()

		if (boolean == False)

		    if (this._Initialized == boolean)
		    endif
            
		    this._Value = constant6

		    System.String string = UnityEngine.ColorUtility.ToHtmlStringRGB()
		    this._Text = string
		    this._Initialized = True
		endif
        
		System.String _Text = this._Text
		return _Text


