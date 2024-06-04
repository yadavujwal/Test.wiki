public String sanitizeString(String inputString) {
    return inputString != null ? StringUtils.defaultString(inputString)
            .replaceAll(blockedList, "")
            .replaceAll(Jsoup.clean(EmojiParser.removeAllEmojis(""), Safelist.none()), "")
            .replaceAll(allowedList != null ? allowedList : "", "")
            : null;
}