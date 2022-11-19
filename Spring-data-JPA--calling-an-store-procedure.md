Spring JPA uses the EntityManager class to execute calls to an stored procedure in our database

	@Autowired
	private EntityManager em;

We can use it in this simple way to execute the calls

	public String callProcedure(String param1, String param2) {
		String out="No data from store procedure..";
		
		StoredProcedureQuery query = this.em.createNamedStoredProcedureQuery("SR.PROCEDURE_NAME");
		
		//	Declare IN/OUT parameters from our store procedure
		query.registerStoredProcedureParameter("entrada_1_proc", String.class, ParameterMode.IN);
		query.registerStoredProcedureParameter("entrada_2_proc", String.class, ParameterMode.IN);
		query.registerStoredProcedureParameter("valor_salida_proc", String.class, ParameterMode.OUT);
		
		//	Initialize the values for our declared parameters
		query.setParameter("entrada_1_proc", param1);
		query.setParameter("entrada_2_proc", param2);
		
		//	Call the stored procedure and get the output
		out = ((String) query.getOutputParameterValue("Result_Param")).toString();
		logger.info("output: "+out);
		
		return out;
	}