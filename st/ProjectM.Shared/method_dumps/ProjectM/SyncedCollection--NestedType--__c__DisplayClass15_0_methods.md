Type: <>c__DisplayClass15_0


	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection/<>c__DisplayClass15_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection/<>c__DisplayClass15_0
	System.Boolean <Combine>b__0(ProjectM.SyncedComponent included)
		ProjectM.SyncedCollection/<>c__DisplayClass15_1 enumeratorInstance = new ProjectM.SyncedCollection/<>c__DisplayClass15_1()

		enumeratorInstance..ctor()
		enumeratorInstance.included = constant10
		System.Collections.Generic.IEnumerable`1<ProjectM.SyncedComponent> allRemoved = this.allRemoved
		System.Func`2<ProjectM.SyncedComponent,System.Boolean> func = new System.Func`2<ProjectM.SyncedComponent,System.Boolean>()

		func..ctor(enumeratorInstance, {'<Combine>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Boolean boolean = System.Linq.Enumerable.Any<ProjectM.SyncedComponent>(allRemoved, func) //(IEnumerable`1 source, Func`2 predicate)
		System.Boolean local8 = boolean == False
		return local8
		throw new System.NullReferenceException()


