Type: MemoizedInteger2Text


	Generated Pseudocode:

	Declaring Type: StunShared.UI.MemoizedInteger2Text
	System.Int32 get_NumberA()
		System.Int32 _IntA = this._IntA
		return _IntA



	Generated Pseudocode:

	Declaring Type: StunShared.UI.MemoizedInteger2Text
	System.Int32 get_NumberB()
		System.Int32 _IntB = this._IntB
		return _IntB



	Generated Pseudocode:

	Declaring Type: StunShared.UI.MemoizedInteger2Text
	System.String GetString(System.Int32 numberA, System.Int32 numberB, System.String formatString)

		if (this._IntA == numberA)

		    if (this._IntB == numberB)

		        if (constant4 == 0)
		        endif
                

		        System.String string = System.String.Format()
		        this._Text = string
		        this._IntA = numberA
		        this._IntB = numberB
		    endif
            
		    System.String _Text = this._Text
		    return _Text


