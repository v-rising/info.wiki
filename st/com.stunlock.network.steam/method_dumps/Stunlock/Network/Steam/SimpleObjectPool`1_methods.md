Type: SimpleObjectPool`1


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.SimpleObjectPool`1
	System.Void .ctor(System.Int32 capacity, System.Func`1<T> newObj, System.Action`1<T> clearObj)

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184CD5A0D
        endif

		INSN_184CD5A0D:
		  = new ()

		if ( != 1)
            goto INSN_184CD5A34
        endif

		INSN_184CD5A34:

		if ( != 1)
            goto INSN_184CD5A45
        endif

		INSN_184CD5A45:
		  = newObj.
		this._Cache = 
		this._New = newObj
		this._Clear = clearObj



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.SimpleObjectPool`1
	System.Void Dispose()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IDisposable' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle()

		System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(typeFromHandle2) //(Type c)

		if (isAssignableFrom == False)

		    .Clear()
		    return
		endif
        
		ulong local6 = 0

		System.Int32 count = .get_Count()

		if (count > 0)

		    T t = .Pop()

		    if (local6 >= constant59)
                goto INSN_184CD5697
            endif
		    local6 += local6
		    local6 += 1

		    INSN_184CD5697:
		      = local6.
		     += IDisposable
		    local6 += 312
		    local6 += constant71
		    throw new System.NullReferenceException()


