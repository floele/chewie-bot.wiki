Fix for incorrect stream.online dates:

    UPDATE streamActivity SET dateTimeTriggered = 
    COALESCE((SELECT taxredemptionDate from userTaxHistory WHERE taxredemptionDate < streamActivity.dateTimeTriggered AND taxredemptionDate > streamActivity.dateTimeTriggered - (5 * 60 * 1000) order by taxredemptionDate ASC LIMIT 1),dateTimeTriggered);