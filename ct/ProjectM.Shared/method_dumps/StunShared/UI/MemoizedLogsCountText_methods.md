Type: MemoizedLogsCountText


	Generated Pseudocode:

	Declaring Type: StunShared.UI.MemoizedLogsCountText
	System.String GetString(System.String formatString, System.Int32 val1, System.Int32 val2)

		if (constant4 == val1)

		    if (this._Val2 == val2)

		        if (this._Initialized == False)
		        endif
                

		        System.String string = System.String.Format()
		        this._Text = string
		        this._Val1 = val1
		        this._Val2 = val2
		    endif
            
		    System.String _Text = this._Text
		    this._Initialized = True
		    return _Text


