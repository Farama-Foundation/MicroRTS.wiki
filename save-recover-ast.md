An AST (iDSL object) can be saved and recovery using the methods `saveSerializable` and `recoverySerializable` from class **SerializableController**. All iDSL's objects are serializable and allow Java to serialize and save the solutions easily.  

### Example
line 1. `String path = System.getProperty("user.dir").concat("/logs2/");` <br>
line 2. `iDSL script1 = BuilderDSLTreeSingleton.getInstance().buildS1Grammar();` <br>
line 3. `SerializableController.saveSerializable(script1, "dsl_test_id_.ser", path);` <br>