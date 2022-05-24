Type: ArchiveQueryResult


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.String get_QueryId()
		System.String QueryId = this.<QueryId>k__BackingField
		return QueryId



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_QueryId(System.String value)
		this.<QueryId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_ReturnCode(System.Int32 value)
		this.<ReturnCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_StatusCode(System.Int32 value)
		this.<StatusCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_FirstId(System.String value)
		this.<FirstId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_LastId(System.String value)
		this.<LastId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_FirstIndex(System.UInt32 value)
		this.<FirstIndex>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_TotalCount(System.UInt32 value)
		this.<TotalCount>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Boolean get_Running()
		System.Boolean Running = this.<Running>k__BackingField
		return Running



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void set_Running(System.Boolean value)
		this.<Running>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void .ctor()

		base..ctor()
		this.<QueryId>k__BackingField = ""
		this.<ReturnCode>k__BackingField = 18446744073709551615
		this.<FirstId>k__BackingField = ""
		this.<LastId>k__BackingField = ""
		ulong local2 = 0
		this.<FirstIndex>k__BackingField = local2
		this.<Running>k__BackingField = local2
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void .ctor(vx_evt_session_archive_query_end_t evt)

		base..ctor()

		System.String query_id = evt.query_id
		this.<QueryId>k__BackingField = query_id

		System.Int32 return_code = evt.return_code
		this.<ReturnCode>k__BackingField = return_code

		System.Int32 status_code = evt.status_code
		this.<StatusCode>k__BackingField = status_code

		System.String first_id = evt.first_id
		this.<FirstId>k__BackingField = first_id

		System.String last_id = evt.last_id
		this.<LastId>k__BackingField = last_id

		System.UInt32 first_index = evt.first_index
		this.<FirstIndex>k__BackingField = first_index

		System.UInt32 count = evt.count
		this.<TotalCount>k__BackingField = count
		this.<Running>k__BackingField = False
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Private.ArchiveQueryResult
	System.Void .ctor(vx_evt_account_archive_query_end_t evt)

		base..ctor()

		System.String query_id = evt.query_id
		this.<QueryId>k__BackingField = query_id
		ulong local6 = 0
		this.<ReturnCode>k__BackingField = constant15
		this.<StatusCode>k__BackingField = constant24
		this.<FirstId>k__BackingField = constant33
		this.<LastId>k__BackingField = constant43
		this.<FirstIndex>k__BackingField = constant55
		this.<Running>k__BackingField = local6
		this.<TotalCount>k__BackingField = constant64
		return
		throw new System.NullReferenceException()


