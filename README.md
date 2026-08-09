# schema.json2
JSON Schema conventions describing the WAAM Logger datasets
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "WAAM Logger Dataset Schema",
  "description": "Machine-readable schema for WAAM Logger experimental, metrology, and descriptor records.",
  "type": "object",

  "properties": {

    "exp_id": {
      "type": "string",
      "description": "Unique identifier assigned to every deposition and derived record."
    },

    "material_id": {
      "type": "string",
      "description": "Material designation (e.g., ER70S-6, 316LSi)."
    },

    "plate_id": {
      "type": "string",
      "description": "Identifier for substrate plate."
    },

    "run_timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp of deposition start."
    },

    "process_parameters": {
      "type": "object",
      "properties": {
        "voltage_V": {
          "type": "number",
          "description": "Commanded arc voltage (V)."
        },
        "wfs_ipm": {
          "type": "number",
          "description": "Wire feed speed (in/min)."
        },
        "travel_speed_mm_s": {
          "type": "number",
          "description": "Torch travel speed (mm/s)."
        },
        "ctwd_mm": {
          "type": "number",
          "description": "Contact tip-to-work distance (mm)."
        }
      }
    },

    "raw_metrology": {
      "type": "object",
      "properties": {
        "raw_scan_path": {
          "type": "string",
          "description": "Path or URL to raw profilometric scan."
        },
        "scan_resolution_um": {
          "type": "number",
          "description": "Profilometer lateral resolution (µm)."
        },
        "scan_valid": {
          "type": "boolean",
          "description": "QC flag indicating successful scan."
        }
      }
    },

    "height_descriptors": {
      "type": "object",
      "description": "Longitudinal height descriptors at seven standardized locations.",
      "properties": {
        "h_i_k": {
          "type": "array",
          "items": { "type": "number" },
          "description": "Height values at locations P_h, P_1, P_2, P_3, P_4, P_5, P_l (mm)."
        },
        "h_mean": {
          "type": "number",
          "description": "Mean height across all locations (mm)."
        },
        "h_var": {
          "type": "number",
          "description": "Variance of height across all locations (mm^2)."
        },
        "h_core_mean": {
          "type": "number",
          "description": "Mean height across interior locations P_1–P_5 (mm)."
        },
        "h_core_var": {
          "type": "number",
          "description": "Variance across interior locations (mm^2)."
        }
      }
    },

    "width_descriptors": {
      "type": "object",
      "description": "Multi-level width descriptors at normalized height fractions.",
      "properties": {
        "width_levels": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "eta": {
                "type": "number",
                "description": "Normalized height fraction (0–1)."
              },
              "width_mm": {
                "type": "number",
                "description": "Width at height fraction (mm)."
              }
            }
          }
        },
        "w_rep": {
          "type": "number",
          "description": "Representative width (typically at η = 0.50)."
        },
        "width_method": {
          "type": "string",
          "enum": ["raw", "fitted", "interpolated", "thresholded"],
          "description": "Method used to compute width."
        }
      }
    },

    "shape_metrics": {
      "type": "object",
      "properties": {
        "aspect_ratio": {
          "type": "number",
          "description": "Height/width ratio."
        },
        "uniformity_longitudinal": {
          "type": "number",
          "description": "Variation across longitudinal sampling locations."
        },
        "uniformity_transverse": {
          "type": "number",
          "description": "Variation across width levels."
        }
      }
    },

    "repeatability": {
      "type": "object",
      "properties": {
        "repeat_scan_id": {
          "type": "integer",
          "description": "Scan index for repeated-scan study."
        },
        "repeat_diff": {
          "type": "number",
          "description": "Difference relative to bead-level mean (mm)."
        },
        "repeat_sd": {
          "type": "number",
          "description": "Standard deviation across repeated scans (mm)."
        },
        "repeat_cv": {
          "type": "number",
          "description": "Coefficient of variation (%)."
        },
        "icc": {
          "type": "number",
          "description": "Intraclass correlation coefficient."
        },
        "instrument_uncertainty_mm": {
          "type": "number",
          "description": "Profilometer measurement uncertainty (mm)."
        }
      }
    },

    "quality_control": {
      "type": "object",
      "properties": {
        "qc_valid_geometry": {
          "type": "boolean",
          "description": "Geometry successfully extracted."
        },
        "qc_stable_deposition": {
          "type": "boolean",
          "description": "No arc instability or feed interruption."
        },
        "qc_notes": {
          "type": "string",
          "description": "Free-text QC annotations."
        }
      }
    },

    "derived_metadata": {
      "type": "object",
      "properties": {
        "condition_id": {
          "type": "string",
          "description": "DOE condition grouping."
        },
        "replicate_index": {
          "type": "integer",
          "description": "Replicate number within condition."
        },
        "material_family": {
          "type": "string",
          "description": "Ferrous / stainless / alloy grouping."
        }
      }
    }
  }
}
