Type: UnitLevelDamageSettingsAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitLevelDamageSettingsAsset
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.UnitLevelDamageSettingsAsset/UnitLevelDamageSettingsArray settings = this.Settings

		ProjectM.UnitLevelDamageSettings[] unitLevelDamageSettingsArray = settings.ToArray()
		System.Collections.Generic.List`1<ProjectM.UnitLevelDamageSettings> list = new System.Collections.Generic.List`1<ProjectM.UnitLevelDamageSettings>()

		list..ctor(unitLevelDamageSettingsArray) //(IEnumerable`1 collection)
		System.Func`2<ProjectM.UnitLevelDamageSettings,System.Single> <>9__2_0 = ProjectM.UnitLevelDamageSettingsAsset/<>c.<>9__2_0

		if (<>9__2_0 == 0)
		    ProjectM.UnitLevelDamageSettingsAsset/<>c <>c = ProjectM.UnitLevelDamageSettingsAsset/<>c.<>9
		    System.Func`2<ProjectM.UnitLevelDamageSettings,System.Single> func = new System.Func`2<ProjectM.UnitLevelDamageSettings,System.Single>()

		    func..ctor(<>c, {'<Convert>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UnitLevelDamageSettingsAsset/<>c.<>9 = func
		endif
        

		System.Linq.IOrderedEnumerable`1<ProjectM.UnitLevelDamageSettings> iOrderedEnumerable = System.Linq.Enumerable.OrderBy<ProjectM.UnitLevelDamageSettings, System.Single>(list, <>9__2_0) //(IEnumerable`1 source, Func`2 keySelector)

		System.Collections.Generic.List`1<ProjectM.UnitLevelDamageSettings> list2 = System.Linq.Enumerable.ToList<ProjectM.UnitLevelDamageSettings>(iOrderedEnumerable) //(IEnumerable`1 source)

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitLevelDamageSettings> dynamicBuffer = .AddBuffer<ProjectM.UnitLevelDamageSettings>()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_184788393
        endif

		System.Int32 int32 = .Add()

		INSN_184788393:

		.Dispose()

		if (local20 != 0)
            goto INSN_1847883DA
        endif
		return

		INSN_1847883DA:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitLevelDamageSettingsAsset
	System.Void .ctor()

		base..ctor()
		return


