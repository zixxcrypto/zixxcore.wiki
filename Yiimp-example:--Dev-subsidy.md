here is the stratum code from fairmine:
else if (strcmp(coind->symbol, "XZX") == 0) {

+        char payees[4];

+        int npayees = 1;

+        char script_dests[4096] = { 0 };

+

+        bool subsidy_enabled = json_get_bool(json_result, "subsidy_enabled");

+        if (subsidy_enabled) {

+            json_value* subsidy = json_get_array(json_result, "subsidy");

+            const char address = json_get_string(subsidy, "address");

+            json_int_t amount = json_get_int(subsidy, "amount");

+            if (address && amount)

+            {

+                char script_payee[128] = { 0 };

+                npayees++;

+                available -= amount;

+                base58_decode(address, script_payee);

+                job_pack_tx(coind, script_dests, amount, script_payee);

+            }

+        }

+

+        bool masternode_payments_enforced = json_get_bool(json_result, "masternode_payments_enforced");

+        if (masternode_payments_enforced) {

+            json_value masternode = json_get_object(json_result, "masternode");

+            if (masternode) {

+                const char *payee = json_get_string(masternode, "payee");

+                json_int_t amount = json_get_int(masternode, "amount");

+                if (payee && amount) {

+                    char script_payee[128] = { 0 };

+                    npayees++;

+                    available -= amount;

+                    base58_decode(payee, script_payee);

+                    job_pack_tx(coind, script_dests, amount, script_payee);

+                }

+            }

+        }