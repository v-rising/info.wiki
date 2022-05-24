Type: PhysicsManagerComponent


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void Create()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void Dispose()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Int32 get_ComponentCount()
		System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent> componentSet = this.componentSet
		System.Int32 _count = componentSet._count
		return _count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void ComponentAction(System.Action`1<MagicaCloth.CoreComponent> act)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent> componentSet = this.componentSet

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local3, local10) //(Object x, Object y)

		    if (boolean2 != False)

		        act.Invoke(local3) //(T obj)
		    endif
            

		    .Dispose()

		    if (local12 != 0)
                goto INSN_1836CA673
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_1836CA673:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void UpdateComponentStatus()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent> componentSet = this.componentSet

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(local2, local9) //(Object x, Object y)

		    if (boolean2 == False)
		          = local2.

		        System.Boolean isInitSuccess = local2.IsInitSuccess

		        if (isInitSuccess != False)
		              = local2.

		            System.Boolean boolean3 = local2.UpdateStatus()
		        endif
                

		        .Dispose()

		        if (local15 != 0)
                    goto INSN_1836CAA58
                endif
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1836CAA58:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void AddComponent(MagicaCloth.CoreComponent comp)
		System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent> componentSet = this.componentSet

		System.Boolean boolean = componentSet.Add(comp) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void RemoveComponent(MagicaCloth.CoreComponent comp)
		System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent> componentSet = this.componentSet

		System.Boolean boolean = componentSet.Contains(comp) //(T item)

		if (boolean != False)
		    System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent> componentSet2 = this.componentSet

		    System.Boolean boolean2 = componentSet2.Remove(comp) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void ReserveDataUpdateParticleComponent(MagicaCloth.ParticleComponent comp)
		System.Collections.Generic.HashSet`1<MagicaCloth.ParticleComponent> dataUpdateParticleSet = this.dataUpdateParticleSet

		System.Boolean boolean = dataUpdateParticleSet.Add(comp) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void DataUpdateParticleComponent()
		ulong local2 = 0
		System.Collections.Generic.HashSet`1<MagicaCloth.ParticleComponent> dataUpdateParticleSet = this.dataUpdateParticleSet

		if ( > local2)

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if (local2 != 0)

		            System.Single single = local2.System.IConvertible.ToSingle()
		        endif
                

		        .Dispose()

		        if (local9 != 0)
                    goto INSN_1836CA7EA
                endif

		        .Clear()
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_1836CA7EA:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerComponent
	System.Void .ctor()
		System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent> hashSet = new System.Collections.Generic.HashSet`1<MagicaCloth.CoreComponent>()

		hashSet..ctor()
		this.componentSet = hashSet
		System.Collections.Generic.HashSet`1<MagicaCloth.ParticleComponent> hashSet2 = new System.Collections.Generic.HashSet`1<MagicaCloth.ParticleComponent>()

		hashSet2..ctor()
		this.dataUpdateParticleSet = hashSet2

		this.Create()
		return


