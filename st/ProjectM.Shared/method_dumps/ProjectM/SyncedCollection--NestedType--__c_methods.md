Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection/<>c
	static System.Void .cctor()
		ProjectM.SyncedCollection/<>c enumeratorInstance = new ProjectM.SyncedCollection/<>c()

		enumeratorInstance..ctor()
		ProjectM.SyncedCollection/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection/<>c
	System.Type <ToCombinedTypeHashSet>b__7_0(ProjectM.SyncedComponent x)
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection/<>c
	System.String <GetSnapshotIdentifier>b__16_0(System.Type x)

		System.Reflection.Module module = x.Module
		return module
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SyncedCollection/<>c
	System.String <GetSnapshotIdentifier>b__16_1(System.Type x)

		System.String name = x.Name

		System.String string = System.String.Concat("COMP_", name) //(String str0, String str1)
		return string
		throw new System.NullReferenceException()


