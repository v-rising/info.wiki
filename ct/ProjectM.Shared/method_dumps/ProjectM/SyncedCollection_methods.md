Type: SyncedCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Int32 get_Count()

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable = this.Combine()

		System.Int32 int32 = System.Linq.Enumerable.Count<ProjectM.SyncedComponent>(iEnumerable) //(IEnumerable`1 source)
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Boolean ContainsComponent(System.Type type)
		ProjectM.SyncedCollection/<>c__DisplayClass5_0 enumeratorInstance = new ProjectM.SyncedCollection/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		enumeratorInstance.type = type

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable = this.Combine()
		System.Func`2<ProjectM.SyncedComponent,System.Boolean> func = new System.Func`2<ProjectM.SyncedComponent,System.Boolean>()

		func..ctor(enumeratorInstance, {'<ContainsComponent>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Boolean boolean = System.Linq.Enumerable.Any<ProjectM.SyncedComponent>(iEnumerable, func) //(IEnumerable`1 source, Func`2 predicate)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Collections.Generic.List`1<ProjectM.SyncedComponent> ToCombinedList()

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable = this.Combine()

		System.Collections.Generic.List`1<ProjectM.SyncedComponent> list = System.Linq.Enumerable.ToList<ProjectM.SyncedComponent>(iEnumerable) //(IEnumerable`1 source)
		return list



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Collections.Generic.HashSet`1<System.Type> ToCombinedTypeHashSet()

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable = this.Combine()
		System.Func`2<ProjectM.SyncedComponent,System.Type> <>9__7_0 = ProjectM.SyncedCollection/<>c.<>9__7_0

		if (<>9__7_0 == 0)
		    ProjectM.SyncedCollection/<>c <>c = ProjectM.SyncedCollection/<>c.<>9
		    System.Func`2<ProjectM.SyncedComponent,System.Type> func = new System.Func`2<ProjectM.SyncedComponent,System.Type>()

		    func..ctor(<>c, {'<ToCombinedTypeHashSet>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.SyncedCollection/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable2 = System.Linq.Enumerable.Select<ProjectM.SyncedComponent, System.Type>(iEnumerable, <>9__7_0) //(IEnumerable`1 source, Func`2 selector)
		System.Collections.Generic.HashSet`1<System.Type> hashSet = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet..ctor(iEnumerable2) //(IEnumerable`1 collection)
		return hashSet



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent> GetSimulated()
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _simulated = this._simulated
		return _simulated



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent> GetIncluded()
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _included = this._included
		return _included



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Collections.Generic.IReadOnlyList`1<ProjectM.SyncedComponent> GetExcluded()
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _excluded = this._excluded
		return _excluded



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Void Include(ProjectM.StunlockBehaviour componentSource)
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _included = this._included

		_included.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Void WillBeSimulated(ProjectM.StunlockBehaviour componentSource)
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _simulated = this._simulated

		_simulated.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Void Exclude(ProjectM.StunlockBehaviour componentSource)
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _excluded = this._excluded

		_excluded.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	ProjectM.SyncedComponent CreateSyncedComponent(ProjectM.StunlockBehaviour component)
		ulong local2 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type type = il2cppMethodInfo.GetType()

		System.String name = type.Name
		this. = typeFromHandle
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> Combine()
		ProjectM.SyncedCollection/<>c__DisplayClass15_0 enumeratorInstance = new ProjectM.SyncedCollection/<>c__DisplayClass15_0()

		enumeratorInstance..ctor()
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _simulated = this._simulated
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _excluded = this._excluded

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable = System.Linq.Enumerable.Concat<ProjectM.SyncedComponent>(_excluded, _simulated) //(IEnumerable`1 first, IEnumerable`1 second)
		enumeratorInstance.allRemoved = iEnumerable
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> _included = this._included
		System.Func`2<ProjectM.SyncedComponent,System.Boolean> func = new System.Func`2<ProjectM.SyncedComponent,System.Boolean>()

		func..ctor(enumeratorInstance, {'<Combine>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable2 = System.Linq.Enumerable.Where<ProjectM.SyncedComponent>(_included, func) //(IEnumerable`1 source, Func`2 predicate)
		return iEnumerable2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	ProjectM.NetworkSnapshotIdentifier GetSnapshotIdentifier()

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable = this.Combine()
		System.Func`2<ProjectM.SyncedComponent,System.Type> <>9__7_0 = ProjectM.SyncedCollection/<>c.<>9__7_0

		if (<>9__7_0 == 0)
		    ProjectM.SyncedCollection/<>c <>c = ProjectM.SyncedCollection/<>c.<>9
		    System.Func`2<ProjectM.SyncedComponent,System.Type> func = new System.Func`2<ProjectM.SyncedComponent,System.Type>()

		    func..ctor(<>c, {'<ToCombinedTypeHashSet>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.SyncedCollection/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> iEnumerable2 = System.Linq.Enumerable.Select<ProjectM.SyncedComponent, System.Type>(iEnumerable, <>9__7_0) //(IEnumerable`1 source, Func`2 selector)
		System.Collections.Generic.HashSet`1<System.Type> hashSet = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet..ctor(iEnumerable2) //(IEnumerable`1 collection)
		System.Func`2<System.Type,System.String> <>9__16_0 = ProjectM.SyncedCollection/<>c.<>9__16_0

		if (<>9__16_0 != 0)
            goto INSN_1836FEE99
        endif
		ProjectM.SyncedCollection/<>c <>c2 = ProjectM.SyncedCollection/<>c.<>9
		System.Func`2<System.Type,System.String> func2 = new System.Func`2<System.Type,System.String>()

		func2..ctor(<>c2, {'<GetSnapshotIdentifier>b__16_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.SyncedCollection/<>c.<>9 = func2

		INSN_1836FEE99:

		System.Linq.IOrderedEnumerable`1<System.Type> iOrderedEnumerable = System.Linq.Enumerable.OrderBy<System.Type, System.String>(hashSet, func2) //(IEnumerable`1 source, Func`2 keySelector)
		System.Func`2<System.Type,System.String> <>9__16_1 = ProjectM.SyncedCollection/<>c.<>9__16_1

		if (<>9__16_1 != 0)
            goto INSN_1836FEF55
        endif
		ProjectM.SyncedCollection/<>c <>c3 = ProjectM.SyncedCollection/<>c.<>9
		System.Func`2<System.Type,System.String> func3 = new System.Func`2<System.Type,System.String>()

		func3..ctor(<>c3, {'<GetSnapshotIdentifier>b__16_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.SyncedCollection/<>c.<>9 = func3

		INSN_1836FEF55:

		System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable3 = System.Linq.Enumerable.Select<System.Type, System.String>(iOrderedEnumerable, func3) //(IEnumerable`1 source, Func`2 selector)

		System.String string = System.String.Join("_", iEnumerable3) //(String separator, IEnumerable`1 values)
		ProjectM.NetworkSnapshotIdentifier networkSnapshotIdentifier = new ProjectM.NetworkSnapshotIdentifier()

		networkSnapshotIdentifier..ctor()
		networkSnapshotIdentifier.Id = string
		return networkSnapshotIdentifier
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> list = new System.Collections.Generic.List`1<ProjectM.SyncedComponent>()

		list..ctor()
		this._included = list
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> list2 = new System.Collections.Generic.List`1<ProjectM.SyncedComponent>()

		list2..ctor()
		this._excluded = list2
		System.Collections.Generic.List`1<ProjectM.SyncedComponent> list3 = new System.Collections.Generic.List`1<ProjectM.SyncedComponent>()

		list3..ctor()
		this._simulated = list3

		base..ctor()
		return


