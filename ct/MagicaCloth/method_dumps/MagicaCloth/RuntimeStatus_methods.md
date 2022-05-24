Type: RuntimeStatus


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> get_parentStatusSet()
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = this.<parentStatusSet>k__BackingField
		return parentStatusSet



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void set_parentStatusSet(System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> value)
		this.<parentStatusSet>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> get_childStatusSet()
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet = this.<childStatusSet>k__BackingField
		return childStatusSet



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void set_childStatusSet(System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> value)
		this.<childStatusSet>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean get_IsActive()

		if (this.isActive == False)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean local2 = this.dispose == False
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean get_IsInitStart()
		System.Boolean initStart = this.initStart
		return initStart



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean get_IsInitComplete()
		System.Boolean init = this.init
		return init



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean get_IsInitSuccess()

		if (this.init == False)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean local2 = this.initError == False
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean get_IsInitError()

		if (this.init == False)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean initError = this.initError
		return initError



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean get_IsDispose()
		System.Boolean dispose = this.dispose
		return dispose



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void SetInitStart()
		this.initStart = True
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void SetInitComplete()
		this.init = True
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void SetInitError()
		this.initError = True
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean SetEnable(System.Boolean sw)
		System.Boolean enable = this.enable
		this.enable = sw
		System.Boolean local3 = enable != sw
		return local3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean SetUserEnable(System.Boolean sw)
		System.Boolean userEnable = this.userEnable
		this.userEnable = sw
		System.Boolean local3 = userEnable != sw
		return local3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean SetRuntimeError(System.Boolean sw)
		System.Boolean runtimeError = this.runtimeError
		this.runtimeError = sw
		System.Boolean local3 = runtimeError != sw
		return local3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void SetDispose()
		this.dispose = True
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean UpdateStatus()
		ulong local2 = 0

		if (this.dispose == local2)

		    if (this.init != local2)

		        if (this.initError == local2)

		            if (this.enable != local2)

		                if (this.userEnable != local2)

		                    if (this.runtimeError == local2)

		                        System.Boolean isParentStatusActive = this.IsParentStatusActive()
		                    else
		                        ulong local6 = 0
		                    endif
                            

		                    System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		                    if (isInstance == False)
                                goto INSN_183618A72
                            endif

		                    if (local6 != 0)
                                goto INSN_183618A53
                            endif

		                    INSN_183618A53:

		                    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		                    System.Boolean isActive = instance.isActive
		                    System.Boolean local10 = isActive != False

		                    INSN_183618A72:

		                    if (local10 != this.isActive)
                                goto INSN_183618A8D
                            endif
		                endif
                        
		                return local2

		                INSN_183618A8D:

		                if (GetEnumerator == 0)
                            goto INSN_183618AA1
                        endif
		                ulong local12 = 0

		                [instruction error - managed method being called is null]

		                INSN_183618AA1:

		                System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean = .MoveNext()

		                if (boolean == False)
                            goto INSN_183618AFA
                        endif

		                if (local2 == 0)
                            goto INSN_183618AD2
                        endif

		                System.Boolean boolean2 = local2.UpdateStatus()

		                INSN_183618AFA:

		                .Dispose()

		                if (local18 != 0)
                            goto INSN_183618B43
                        endif
		                return True
		                throw new System.NullReferenceException()

		                INSN_183618B43:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void AddParentStatus(MagicaCloth.RuntimeStatus status)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = this.<parentStatusSet>k__BackingField

		System.Boolean boolean = parentStatusSet.Add(status) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void RemoveParentStatus(MagicaCloth.RuntimeStatus status)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = this.<parentStatusSet>k__BackingField

		System.Boolean boolean = parentStatusSet.Remove(status) //(T item)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet2 = this.<parentStatusSet>k__BackingField
		ulong local5 = 0

		System.Boolean boolean2 = parentStatusSet2.Remove(local5) //(T item)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet3 = this.<parentStatusSet>k__BackingField

		if ( == 0)
		    System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet = this.<childStatusSet>k__BackingField

		    if ( == 0)
		        System.Action disconnectedAction = this.DisconnectedAction

		        if (disconnectedAction != 0)

		            disconnectedAction.Invoke()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void AddChildStatus(MagicaCloth.RuntimeStatus status)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet = this.<childStatusSet>k__BackingField

		System.Boolean boolean = childStatusSet.Add(status) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void RemoveChildStatus(MagicaCloth.RuntimeStatus status)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet = this.<childStatusSet>k__BackingField

		System.Boolean boolean = childStatusSet.Remove(status) //(T item)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet2 = this.<childStatusSet>k__BackingField
		ulong local5 = 0

		System.Boolean boolean2 = childStatusSet2.Remove(local5) //(T item)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = this.<parentStatusSet>k__BackingField

		if ( == 0)
		    System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet3 = this.<childStatusSet>k__BackingField

		    if ( == 0)
		        System.Action disconnectedAction = this.DisconnectedAction

		        if (disconnectedAction != 0)

		            disconnectedAction.Invoke()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void LinkParentStatus(MagicaCloth.RuntimeStatus parent)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = this.<parentStatusSet>k__BackingField

		System.Boolean boolean = parentStatusSet.Add(parent) //(T item)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet = parent.<childStatusSet>k__BackingField

		System.Boolean boolean2 = childStatusSet.Add(this) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void UnlinkParentStatus(MagicaCloth.RuntimeStatus parent)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = this.<parentStatusSet>k__BackingField

		System.Boolean boolean = parentStatusSet.Remove(parent) //(T item)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet2 = this.<parentStatusSet>k__BackingField
		ulong local5 = 0

		System.Boolean boolean2 = parentStatusSet2.Remove(local5) //(T item)
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet3 = this.<parentStatusSet>k__BackingField

		if ( == 0)
		    System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet = this.<childStatusSet>k__BackingField

		    if ( == 0)
		        System.Action disconnectedAction = this.DisconnectedAction

		        if (disconnectedAction != 0)

		            disconnectedAction.Invoke()
		        endif
                
		        System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet2 = parent.<childStatusSet>k__BackingField

		        System.Boolean boolean3 = childStatusSet2.Remove(this) //(T item)
		        System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet3 = parent.<childStatusSet>k__BackingField
		        ulong local14 = 0

		        System.Boolean boolean4 = childStatusSet3.Remove(local14) //(T item)
		        System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet4 = parent.<parentStatusSet>k__BackingField

		        if ( != 0)
                    goto INSN_183618963
                endif
		        System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> childStatusSet4 = parent.<childStatusSet>k__BackingField

		        if ( != 0)
                    goto INSN_183618963
                endif
		        System.Action disconnectedAction2 = parent.DisconnectedAction

		        if (disconnectedAction2 == 0)
                    goto INSN_183618963
                endif

		        disconnectedAction2.Invoke()

		        INSN_183618963:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Boolean IsParentStatusActive()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = this.<parentStatusSet>k__BackingField

		if ( != local1)

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if (local1 != 0)

		            if ( != 0)

		                if ( == 0)
		                    local3 += 1
		                else
		                    local3 += 1
		                endif
                        

		                .Dispose()

		                if (constant20 != 0)
                            goto INSN_1836185C3
                        endif

		                if (local3 == 0)
                            goto INSN_183618595
                        endif
		                System.Int32 -1 = 4294967295

		                if ( != 79)
                            goto INSN_183618595
                        endif
		                return local2

		                INSN_183618595:
		                ulong local11 = 0
		                return local11
		            endif
                    
		            return True
		            throw new System.NullReferenceException()

		            INSN_1836185C3:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RuntimeStatus
	System.Void .ctor()
		this.userEnable = True
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> hashSet = new System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>()

		hashSet..ctor()
		this.<parentStatusSet>k__BackingField = hashSet
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> hashSet2 = new System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus>()

		hashSet2..ctor()
		this.<childStatusSet>k__BackingField = hashSet2

		base..ctor()
		return


