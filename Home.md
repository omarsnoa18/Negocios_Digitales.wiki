Welcome to the Negocios_Digitales wiki!

Primera pagina para las lecciones aprendidas en ND,

Editando Código : 

             SELECT TRAMITES.SOB_FOLIO_CAPTURA                          FOLIOCAPTURA,  
                                  tramites.fff                            EXPEDIENTE,  
                        case WHEN cat_secciones_lie.SEL_ID_SECCION=1 then 
                       (SELECT SOB_NOM_RAZON_SOCIAL FROM  OP_SUJETOS_OBLIGADOS)
                                              