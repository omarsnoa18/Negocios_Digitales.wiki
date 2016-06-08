Welcome to the Negocios_Digitales wiki!


Primera pagina para las lecciones aprendidas en ND, Editando Codigo : 
SELECT *  FROM 
       (SELECT TRAMITES.SOB_FOLIO_CAPTURA                          FOLIOCAPTURA,  
                             tramites.fff                            EXPEDIENTE,  
           case WHEN cat_secciones_lie.SEL_ID_SECCION=1 then 
                       (SELECT SOB_NOM_RAZON_SOCIAL FROM  OP_SUJETOS_OBLIGADOS
                                                    WHERE SOB_FOLIO_CAPTURA=FNOBTFOLIOCAPTURA_ULTIMO(TRAMITES.FFF,1,tramites.sob_folio_inscripcion,tramites.SOB_FOLIO_CAPTURA))  
                 WHEN cat_secciones_lie.SEL_ID_SECCION=2 then  
                       (select SOB_NOM_RAZON_SOCIAL  FROM  OP_SUJETOS_OBLIGADOS  
                                                    WHERE SOB_FOLIO_CAPTURA=FNOBTFOLIOCAPTURA_ULTIMO(tramites.fff,4,tramites.sob_folio_inscripcion,tramites.SOB_FOLIO_CAPTURA)) 
                 WHEN CAT_SECCIONES_LIE.SEL_ID_SECCION=3 THEN  
                       (select SOB_NOM_RAZON_SOCIAL from  op_sujetos_obligados 
                                                    WHERE SOB_FOLIO_CAPTURA=FNOBTFOLIOCAPTURA_ULTIMO(tramites.fff,9,tramites.sob_folio_inscripcion,tramites.SOB_FOLIO_CAPTURA)) 
         END razonSocial,  
                                             cat_secciones_lie.SEL_DESC_SECCION,  
                                              tramites.SOB_FEC_ALTA_SOL_CAPTURA, 
                                                           tramites.TIPOTRAMITE,  
                                                             tramites.ejercicio,  
                                                             tramites.trimestre,  
                                                     tramites.SOB_FOLIO_TRAMITE, 
                                               cat_secciones_lie.SEL_ID_SECCION,  
                                                    tramites.PRV_FECHA_REGISTRO,  
                                                  tramites.SOB_FEC_ALTA_TRAMITE,  
                                            tramites.SOB_FEC_MODIFICACION_AVISO,
                                                               tramites.ESTATUS,
                                                    tramites.ETR_ID_STS_TRAMITE,  
                                                tramites.ECA_ID_ESTATUS_CAPTURA, 
         CASE WHEN cat_secciones_lie.SEL_ID_SECCION=1  THEN  
                       (SELECT DOM_ID_ENT_FEDERATIVA  FROM OP_DOMICILIOS  
                         WHERE DOM_FOLIO_CAP_OBLIG=FNOBTFOLIOCAPTURA_ULTIMO(tramites.fff,2, tramites.sob_folio_inscripcion,tramites.SOB_FOLIO_CAPTURA) AND DOM_ESTATUS_REGISTRO = 'A' )  
              WHEN cat_secciones_lie.SEL_ID_SECCION=2 THEN 
                       (SELECT DOM_ID_ENT_FEDERATIVA FROM OP_DOMICILIOS 
                         WHERE DOM_FOLIO_CAP_OBLIG=FNOBTFOLIOCAPTURA_ULTIMO(tramites.fff,5, tramites.sob_folio_inscripcion,tramites.SOB_FOLIO_CAPTURA) AND DOM_ESTATUS_REGISTRO = 'A' ) 
         END ENTIDAD, 
         CASE WHEN cat_secciones_lie.SEL_ID_SECCION=1 THEN 
                       (SELECT DOM_ID_MUNICIPIO FROM OP_DOMICILIOS 
                         WHERE DOM_FOLIO_CAP_OBLIG=FNOBTFOLIOCAPTURA_ULTIMO(tramites.fff,2, tramites.sob_folio_inscripcion,tramites.SOB_FOLIO_CAPTURA) AND DOM_ESTATUS_REGISTRO = 'A' ) 
              WHEN cat_secciones_lie.SEL_ID_SECCION=2 THEN 
                       (SELECT DOM_ID_MUNICIPIO FROM OP_DOMICILIOS 
                         WHERE DOM_FOLIO_CAP_OBLIG=FNOBTFOLIOCAPTURA_ULTIMO(tramites.fff,5, tramites.sob_folio_inscripcion,tramites.SOB_FOLIO_CAPTURA) AND DOM_ESTATUS_REGISTRO = 'A' ) 
         END MUNICIPIO, tramites.SOB_ID_TIPO_SUJETO_OBLIGADO 
FROM (
        SELECT OP_SUJETOS_OBLIGADOS.SOB_FOLIO_CAPTURA, 
               OP_SUJETOS_OBLIGADOS.sob_folio_inscripcion, 
               OP_SUJETOS_OBLIGADOS.SOB_NUM_EXPEDIENTE fff, 
               OP_SUJETOS_OBLIGADOS.SOB_FEC_ALTA_SOL_CAPTURA, 
               OP_SUJETOS_OBLIGADOS.SOB_ID_SECCION_LIE SOB_ID_SECCION_LIE, 
        CASE WHEN CAT_TIPO_TRAMITES.TT_ID_TIPOTRAMITE=5 THEN 
                  'Aviso de Modificación' || '-'  || cat_config_modific_x_seccion.CMS_DESCRIPCION 
        ELSE 
        CAT_TIPO_TRAMITES.TT_DESCRIPCION 
        END TIPOTRAMITE , 
        CASE WHEN OP_SUJETOS_OBLIGADOS.SOB_ID_TIPO_TRAMITE=4 AND op_sujetos_obligados.SOB_ID_SECCION_LIE  =1    THEN 
                  OP_FINANCIERA_ECONOMICO_SECI.FEI_EJE_FISCAL 
             WHEN (OP_SUJETOS_OBLIGADOS.SOB_ID_TIPO_TRAMITE=4 AND op_sujetos_obligados.SOB_ID_SECCION_LIE   =2) THEN 
                  OP_FINANCIERA_ECONOMI_SECII.FED_EJE_FISCAL 
             WHEN (OP_SUJETOS_OBLIGADOS.SOB_ID_TIPO_TRAMITE=5 AND op_sujetos_obligados.SOB_ID_SECCION_LIE   =1) THEN 
                  OP_ING_EGR_SECI.IESI_EJE_FISCAL 
             WHEN (OP_SUJETOS_OBLIGADOS.SOB_ID_TIPO_TRAMITE=5 AND op_sujetos_obligados.SOB_ID_SECCION_LIE   =2) THEN 
                  OP_ING_EGR_SECCII.IESD_EJE_FISCAL 
             ELSE NULL 
        END ejercicio, 
        CASE WHEN (OP_SUJETOS_OBLIGADOS.SOB_ID_TIPO_TRAMITE=5 AND op_sujetos_obligados.SOB_ID_SECCION_LIE   =1) THEN 
                   OP_ING_EGR_SECI.IESI_TRIMESTRE_REPORTADO 
             WHEN (OP_SUJETOS_OBLIGADOS.SOB_ID_TIPO_TRAMITE=5 AND op_sujetos_obligados.SOB_ID_SECCION_LIE   =2) THEN 
                   OP_ING_EGR_SECCII.IESD_TRIMESTRE_REPORTADO 
             ELSE NULL 
        END trimestre, 
                   OP_SUJETOS_OBLIGADOS.SOB_FOLIO_TRAMITE, 
                   op_pre_reg_ventanilla.PRV_FECHA_REGISTRO, 
                   OP_SUJETOS_OBLIGADOS.SOB_FEC_ALTA_TRAMITE, 
                   OP_SUJETOS_OBLIGADOS.SOB_FEC_MODIFICACION_AVISO , 
        CASE WHEN CAT_ESTATUS_TRAMITE.ETR_ID_STS_TRAMITE IS NULL THEN
                   CAT_ESTATUS_CAPTURA.ECA_DESCRIPCION_STS 
            ELSE CAT_ESTATUS_TRAMITE.ETR_DESCRIPCION_STS 
        END ESTATUS,
                   CAT_ESTATUS_TRAMITE.ETR_ID_STS_TRAMITE, 
                   CAT_ESTATUS_CAPTURA.ECA_ID_ESTATUS_CAPTURA, 
                   OP_SUJETOS_OBLIGADOS.SOB_ID_TIPO_SUJETO_OBLIGADO 
        FROM op_sujetos_obligados 
        LEFT OUTER JOIN op_pre_reg_ventanilla 
                     ON op_sujetos_obligados.SOB_FOLIO_CAPTURA = op_pre_reg_ventanilla.PRV_FOLIO_CAPTURA_SOB 
        LEFT OUTER JOIN cat_config_modific_x_seccion 
                     ON cat_config_modific_x_seccion.CMS_ID_MODIFIC_SECC_LIE = OP_SUJETOS_OBLIGADOS.SOB_ID_MODIFIC_SECC_LIE 
             INNER JOIN CAT_TIPO_TRAMITES 
                     ON CAT_TIPO_TRAMITES.TT_ID_TIPOTRAMITE = op_sujetos_obligados.SOB_ID_TIPO_TRAMITE 
        LEFT OUTER JOIN OP_FINANCIERA_ECONOMI_SECII 
                     ON OP_FINANCIERA_ECONOMI_SECII.FED_FOLIO_CAPTURA=op_sujetos_obligados.sob_folio_captura 
        LEFT OUTER JOIN OP_FINANCIERA_ECONOMICO_SECI 
                     ON op_sujetos_obligados.sob_folio_captura=OP_FINANCIERA_ECONOMICO_SECI.fei_folio_captura 
        LEFT OUTER JOIN OP_ING_EGR_SECI 
                     ON OP_ING_EGR_SECI.IESI_FOLIO_CAPTURA = op_sujetos_obligados.SOB_FOLIO_CAPTURA 
        LEFT OUTER JOIN OP_ING_EGR_SECCII 
                     ON OP_ING_EGR_SECCII.IESD_FOLIO_CAPTURA          = op_sujetos_obligados.SOB_FOLIO_CAPTURA 
        LEFT OUTER JOIN CAT_ESTATUS_TRAMITE 
                     ON CAT_ESTATUS_TRAMITE.ETR_ID_STS_TRAMITE=op_sujetos_obligados.SOB_ID_ESTATUS_TRAMITE  
             INNER JOIN CAT_ESTATUS_CAPTURA 
                     ON CAT_ESTATUS_CAPTURA.ECA_ID_ESTATUS_CAPTURA=OP_SUJETOS_OBLIGADOS.SOB_ID_ESTATUS_CAPTURA     
WHERE SOB_ID_TIPO_TRAMITE = 5 
  AND SOB_ESTATUS_REGISTRO='A'
  AND SOB_ID_ESTATUS_CAPTURA=2  
  AND SOB_ID_ESTATUS_EXPEDIENTE IS NULL  
  AND SOB_ID_ESTATUS_TRAMITE =1  
  AND op_pre_reg_ventanilla.PRV_ID_REG_VENTANILLA IS NULL) tramites  
  INNER JOIN CAT_SECCIONES_LIE  
          ON CAT_SECCIONES_LIE.SEL_ID_SECCION=tramites.SOB_ID_SECCION_LIE ) busq 
order by razonSocial;
