Type: CopyTransactionByIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyTransactionByIndexOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyTransactionByIndexOptionsInternal
	System.Void set_TransactionIndex(System.UInt32 value)
		this.m_TransactionIndex = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyTransactionByIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.Ecom.CopyTransactionByIndexOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 TransactionIndex = other.<TransactionIndex>k__BackingField
		    this.m_TransactionIndex = TransactionIndex
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyTransactionByIndexOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Ecom.CopyTransactionByIndexOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


