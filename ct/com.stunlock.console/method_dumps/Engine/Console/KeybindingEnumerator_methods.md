Type: KeybindingEnumerator


	Generated Pseudocode:

	Declaring Type: Engine.Console.KeybindingEnumerator
	System.Void .ctor(Engine.Console.ConsoleProfile profile)
		this._ConsoleProfile = profile
		this._LoopingTempBindings = True

		if (constant1 == 0)
		    ulong local2 = 0
		    this._CurrentEnumerator = local2
		    this._CurrentEnumerator.index = local2
		    this._CurrentEnumerator.current = local2
		    return
		endif
        

		System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding> temporaryKeybindingsEnumerator = .GetTemporaryKeybindingsEnumerator()
		this._CurrentEnumerator = constant5



	Generated Pseudocode:

	Declaring Type: Engine.Console.KeybindingEnumerator
	Engine.Console.GameEngineImplementation.IKeybinding get_Current()
		T current = this._CurrentEnumerator.current
		return current
		return constant4



	Generated Pseudocode:

	Declaring Type: Engine.Console.KeybindingEnumerator
	System.Boolean MoveNext()
		ulong local1 = 0

		if (constant6 != local1)

		    if (this._LoopingTempBindings != local1)

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)
                    goto INSN_1856CA980
                endif

		        System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding> localAndInheritedKeybindingEnumerator = .GetLocalAndInheritedKeybindingEnumerator()
		        this._CurrentEnumerator = constant14
		        this._LoopingTempBindings = False
		    endif
            

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_1856CA992
            endif

		    System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding> temporaryKeybindingsEnumerator = .GetTemporaryKeybindingsEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_1856CA980
            endif

		    if (boolean3 == False)
                goto INSN_1856CA924
            endif

		    INSN_1856CA980:
		    return True
		endif
        
		ulong local12 = 0
		return local12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.KeybindingEnumerator
	System.Void Reset()
		this._LoopingTempBindings = True

		if (constant1 == 0)
		    ulong local1 = 0
		    this._CurrentEnumerator = local1
		    this._CurrentEnumerator = local1
		    this._CurrentEnumerator = local1
		    return
		endif
        

		System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding> temporaryKeybindingsEnumerator = .GetTemporaryKeybindingsEnumerator()
		this._CurrentEnumerator = constant5



	Generated Pseudocode:

	Declaring Type: Engine.Console.KeybindingEnumerator
	System.Void Dispose()



	Generated Pseudocode:

	Declaring Type: Engine.Console.KeybindingEnumerator
	System.Object System.Collections.IEnumerator.get_Current()
		T current = this._CurrentEnumerator.current
		return current
		return constant4



	Generated Pseudocode:

	Declaring Type: Engine.Console.KeybindingEnumerator
	Engine.Console.KeybindingEnumerator GetEnumerator()
		this._ConsoleProfile = constant1
		this._CurrentEnumerator.index = 
		return this


