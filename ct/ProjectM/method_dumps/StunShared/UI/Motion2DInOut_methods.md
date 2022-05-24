Type: Motion2DInOut


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DInOut
	StunShared.UI.Evaluateable/State Evaluate(System.Boolean show)
		ulong local3 = 0
		ulong local4 = 0

		if (show == False)
		    System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding> outMotions = this.OutMotions

		    if (outMotions != 0)

		        if ( != local3)

		            if (this._Direction != local3)
		                ulong local6 = 0

		                System.Single unscaledTime = UnityEngine.Time.unscaledTime
		                this._OutTime = unscaledTime
		            endif
                    
		            this._Direction = local4

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean = .MoveNext()

		            if (boolean == False)
                        goto INSN_1835CD0A4
                    endif
		            ulong local13 = 0

		            System.Single unscaledTime2 = UnityEngine.Time.unscaledTime
		            ulong local18 = 0

		            System.Single single = System.Math.Max(local18, unscaledTime2) //(Single val1, Single val2)
		            unscaledTime2 = single

		            System.String string = local3.ToString()

		            if (string == 2)
                        goto INSN_1835CD000
                    endif

		            INSN_1835CD0A4:

		            .Dispose()

		            if (constant31 != 0)
                        goto INSN_1835CD25E
                    endif

		            if (local21 != 2)
                        goto INSN_1835CD0FE
                    endif

		            UnityEngine.GameObject gameObject = .gameObject
		            ulong local26 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject, local26) //(GameObject gameObject, Boolean isActive)

		            INSN_1835CD0FE:
		        else

		            UnityEngine.GameObject gameObject2 = base.gameObject
		            ulong local30 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject2, local30) //(GameObject gameObject, Boolean isActive)
		        endif
                
		        return 2
		    endif
            

		    UnityEngine.GameObject gameObject3 = base.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject3, True) //(GameObject gameObject, Boolean isActive)
		    System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding> inMotions = this.InMotions

		    if (inMotions != 0)

		        if ( != local4)

		            if (this._Direction != 1)
		                ulong local35 = 0

		                System.Single unscaledTime3 = UnityEngine.Time.unscaledTime
		                this._InTime = unscaledTime3
		            endif
                    
		            this._Direction = 1

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 == False)
                        goto INSN_1835CD21B
                    endif
		            ulong local42 = 0

		            System.Single unscaledTime4 = UnityEngine.Time.unscaledTime

		            System.String string2 = local3.ToString()

		            if (string2 == 2)
                        goto INSN_1835CD1C0
                    endif

		            INSN_1835CD21B:

		            .Dispose()

		            if (constant55 != 0)
                        goto INSN_1835CD275
                    endif
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1835CD25E:

		            INSN_1835CD275:



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DInOut
	System.Void Evaluate(StunShared.UI.Motion2DInOut/Direction direction, System.Single t)
		. = 18446744073709551614
		System.Int32 local3 = direction.value__
		ulong local4 = 0
		ulong local5 = 0

		if (local3 == 0)
		    System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding> outMotions = this.OutMotions

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.String string = local4.ToString()
		    endif
            
		    local5 += 1

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_1835CCEC0
            endif

		    if (local5 == 0)
                goto INSN_1835CCE17
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 116)
                goto INSN_1835CCE17
            endif
		    return
		endif
        

		if (local3 != 1)
            goto INSN_1835CCDF6
        endif

		INSN_1835CCE17:
		System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding> inMotions = this.InMotions

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1835CCE87
        endif

		System.String string2 = local4.ToString()

		INSN_1835CCE87:

		.Dispose()

		if (constant42 != 0)
            goto INSN_1835CCED7
        endif
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1835CCEC0:

		INSN_1835CCED7:



	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DInOut
	System.Void .ctor()
		this._OutTime = -3.4028235E+38

		base..ctor()
		return


