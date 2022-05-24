Type: <>c


	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization/<>c
	static System.Void .cctor()
		StunLocalization.DevLocalization/<>c enumeratorInstance = new StunLocalization.DevLocalization/<>c()

		enumeratorInstance..ctor()
		StunLocalization.DevLocalization/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization/<>c
	System.Int32 <GetLeafsSortedByGUID>b__18_0(StunLocalization.LocalizationTreeNode x, StunLocalization.LocalizationTreeNode y)
		System.Guid guid = y.LocalizationData.Guid

		System.Int32 int32 = .CompareTo(guid) //(Guid value)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization/<>c
	System.Int32 <GetLeafsSortedByKey>b__19_0(StunLocalization.LocalizationTreeNode x, StunLocalization.LocalizationTreeNode y)
		StunLocalization.DeveloperLocalizationData localizationData = x.LocalizationData
		System.Int32 2 = 2

		System.Int32 int32 = System.String.Compare()
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization/<>c
	System.Int32 <SortNodes>b__37_0(StunLocalization.LocalizationTreeNode x, StunLocalization.LocalizationTreeNode y)
		System.String name = x.Name
		System.String name2 = y.Name
		System.Int32 2 = 2

		System.Int32 int32 = System.String.Compare(name, name2, 2) //(String strA, String strB, StringComparison comparisonType)
		return int32
		throw new System.NullReferenceException()


